# Execution Flow Diagram (SSE + Redis Architecture)

## 1. High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WC[Web Client]
        OC[Other Clients]
    end

    subgraph "API Gateway"
        LB[Load Balancer]
    end

    subgraph "Application Services"
        API[API Server]
        AUTH[Auth Service]
        FRAUD[Anti-Fraud Service]
        SCORE[Score Service]
        SSE[SSE Manager]
    end

    subgraph "Data Layer"
        REDIS[(Redis Sorted Sets)]
        DB[(Database Persistence)]
    end

    WC -->|HTTP/SSE| LB
    OC -->|HTTP/SSE| LB
    LB --> API
    API --> AUTH
    API --> FRAUD
    API --> SCORE
    API --> SSE

    SCORE -->|O log N| REDIS
    FRAUD -->|Rate Limiting| REDIS
    SSE -->|Read Rankings| REDIS
    SCORE -->|Async Persist| DB

    SSE -.->|Real-time Updates| WC
    SSE -.->|Real-time Updates| OC

    style REDIS fill:#ff6b6b
    style DB fill:#4ecdc4
    style SSE fill:#45b7d1
    style SCORE fill:#96ceb4
```

## 2. Score Update Process Flow

```mermaid
flowchart TD
    START([User Completes Action]) --> HASH[Calculate Action Hash]
    HASH --> REQ[Send POST /api/v1/score/update]
    REQ --> AUTH_CHECK{Valid JWT Token?}

    AUTH_CHECK -->|No| UNAUTH[Return 401 Unauthorized]
    AUTH_CHECK -->|Yes| RATE_CHECK[Check Rate Limits in Redis]

    RATE_CHECK --> RATE_VALID{Within Rate Limits?}
    RATE_VALID -->|No| RATE_ERROR[Return 429 Too Many Requests]
    RATE_VALID -->|Yes| VALIDATE[Validate Action Data & Hash]

    VALIDATE --> REDIS_UPDATE[Execute Atomic Redis Lua Script]

    subgraph "Atomic Redis Operations"
        REDIS_UPDATE --> GET_CURRENT[Get Current Score & Rank]
        GET_CURRENT --> ADD_SCORE[Add Score Increment]
        ADD_SCORE --> UPDATE_USER[Update User Metadata]
        UPDATE_USER --> GET_NEW[Get New Rank]
    end

    GET_NEW --> SUCCESS[Return Success Response]
    SUCCESS --> ASYNC_DB[Queue Database Update]
    SUCCESS --> SSE_BROADCAST[Trigger SSE Broadcast]

    SSE_BROADCAST --> NOTIFY_ALL[Notify All Connected Clients]
    ASYNC_DB --> AUDIT_LOG[Update Audit Trail]

    UNAUTH --> END([End])
    RATE_ERROR --> END
    NOTIFY_ALL --> END
    AUDIT_LOG --> END

    style START fill:#e1f5fe
    style SUCCESS fill:#c8e6c9
    style REDIS_UPDATE fill:#ffcdd2
    style SSE_BROADCAST fill:#f3e5f5
    style END fill:#f5f5f5
```

## 3. SSE Connection Management Flow

```mermaid
flowchart TD
    CONNECT([Client Requests SSE Connection]) --> SSE_AUTH{Valid JWT Token?}

    SSE_AUTH -->|No| REJECT[Close Connection - 401]
    SSE_AUTH -->|Yes| REGISTER[Register Client in SSE Manager]

    REGISTER --> GET_INITIAL[Get Initial Leaderboard from Redis]
    GET_INITIAL --> SEND_INITIAL[Send Initial Data via SSE]
    SEND_INITIAL --> START_HEARTBEAT[Start Heartbeat Timer]

    START_HEARTBEAT --> LISTEN[Listen for Score Updates]

    LISTEN --> UPDATE_EVENT{Score Update Event?}
    UPDATE_EVENT -->|Yes| FETCH_NEW[Fetch Updated Leaderboard]
    UPDATE_EVENT -->|No| HEARTBEAT_CHECK{Heartbeat Time?}

    FETCH_NEW --> BROADCAST[Broadcast to All Clients]
    BROADCAST --> LISTEN

    HEARTBEAT_CHECK -->|Yes| SEND_HEARTBEAT[Send Heartbeat Ping]
    HEARTBEAT_CHECK -->|No| LISTEN
    SEND_HEARTBEAT --> LISTEN

    LISTEN --> DISCONNECT{Client Disconnected?}
    DISCONNECT -->|Yes| CLEANUP[Remove from SSE Manager]
    DISCONNECT -->|No| LISTEN

    REJECT --> END([End])
    CLEANUP --> END

    style CONNECT fill:#e1f5fe
    style REGISTER fill:#c8e6c9
    style BROADCAST fill:#fff3e0
    style END fill:#f5f5f5
```

## 4. Redis Operations Flow

```mermaid
flowchart LR
    subgraph "Score Update Operations"
        UPDATE[Score Update Request] --> LUA[Execute Lua Script]
        LUA --> ZSCORE[ZSCORE: Get Current Score]
        ZSCORE --> ZRANK[ZREVRANK: Get Current Rank]
        ZRANK --> ZADD[ZADD: Update Score]
        ZADD --> HSET[HSET: Update User Data]
        HSET --> NEWRANK[ZREVRANK: Get New Rank]
        NEWRANK --> RESULT[Return Results]
    end

    subgraph "Leaderboard Query"
        QUERY[Leaderboard Request] --> ZREV[ZREVRANGE: Get Top 10]
        ZREV --> HMGET[HMGET: Get Usernames]
        HMGET --> COMBINE[Combine Data]
        COMBINE --> RESPONSE[Return Leaderboard]
    end

    subgraph "Rate Limiting"
        RATE[Rate Check] --> ZREM[ZREMRANGEBYSCORE: Clean Old]
        ZREM --> ZCARD[ZCARD: Count Actions]
        ZCARD --> CHECK{Under Limit?}
        CHECK -->|Yes| ZADD_RATE[ZADD: Add New Action]
        CHECK -->|No| REJECT_RATE[Reject Request]
    end

    style LUA fill:#ffcdd2
    style ZREV fill:#c8e6c9
    style RATE fill:#fff3e0
```

## 5. Error Handling and Resilience Flow

```mermaid
flowchart TD
    REQUEST[Incoming Request] --> REDIS_CHECK{Redis Available?}

    REDIS_CHECK -->|Yes| NORMAL[Normal Redis Operations]
    REDIS_CHECK -->|No| FALLBACK[Fallback to Database]

    NORMAL --> REDIS_OP[Execute Redis Commands]
    REDIS_OP --> REDIS_SUCCESS{Operation Successful?}

    REDIS_SUCCESS -->|Yes| SUCCESS_RESPONSE[Return Success]
    REDIS_SUCCESS -->|No| ERROR_LOG[Log Redis Error]
    ERROR_LOG --> FALLBACK

    FALLBACK --> DB_OP[Direct Database Operations]
    DB_OP --> DB_SUCCESS{DB Operation Successful?}

    DB_SUCCESS -->|Yes| DEGRADED[Return Degraded Response]
    DB_SUCCESS -->|No| ERROR_RESPONSE[Return Error Response]

    subgraph "SSE Error Handling"
        SSE_ERROR[SSE Connection Lost] --> AUTO_RECONNECT[Browser Auto-Reconnect]
        AUTO_RECONNECT --> RETRY_AUTH[Re-authenticate]
        RETRY_AUTH --> RECONNECT_SUCCESS{Reconnection Successful?}
        RECONNECT_SUCCESS -->|Yes| RESTORE[Restore Connection]
        RECONNECT_SUCCESS -->|No| MANUAL_REFRESH[Manual Page Refresh]
    end

    SUCCESS_RESPONSE --> END([End])
    DEGRADED --> END
    ERROR_RESPONSE --> END
    RESTORE --> END
    MANUAL_REFRESH --> END

    style FALLBACK fill:#ffcdd2
    style DEGRADED fill:#fff3e0
    style ERROR_RESPONSE fill:#ffebee
    style SUCCESS_RESPONSE fill:#c8e6c9
```

## 6. Data Consistency and Performance Flow

```mermaid
graph TB
    subgraph "Write Path (Score Updates)"
        W1[Score Update] --> W2[Redis Sorted Set Update O log N]
        W2 --> W3[Immediate Response to Client]
        W3 --> W4[Async Database Persistence]
        W4 --> W5[SSE Broadcast to Clients]
    end

    subgraph "Read Path (Leaderboard)"
        R1[Leaderboard Request] --> R2[Redis Query O log N + K]
        R2 --> R3[Sub-millisecond Response]
    end

    subgraph "Performance Characteristics"
        P1[Redis Operations] --> P2[O log N Score Updates]
        P1 --> P3[O log N + K Range Queries]
        P1 --> P4[O 1 Score Lookups]
        P1 --> P5[Sub-ms Latency]
    end

    subgraph "Consistency Model"
        C1[Eventual Consistency] --> C2[Redis: Immediate]
        C1 --> C3[Database: Async]
        C1 --> C4[Audit Trail: Delayed]
    end

    style W2 fill:#ff6b6b
    style R2 fill:#4ecdc4
    style P1 fill:#45b7d1
    style C1 fill:#96ceb4
```

## Architecture Flow Description

### 1. SSE Connection Flow

1. **Connection Request**: Client requests SSE connection with JWT token
2. **Authentication**: Server validates token before establishing SSE stream
3. **Initial Data**: Server sends current leaderboard from Redis sorted set
4. **Heartbeat**: Regular heartbeat messages maintain connection health
5. **Auto-Reconnection**: Browser automatically handles reconnection on failure

### 2. Score Update Flow (Redis-Optimized)

1. **Action Completion**: User completes action, client calculates verification hash
2. **Authentication**: JWT token validation for secure access
3. **Rate Limiting**: Redis-based sliding window check using sorted sets
4. **Atomic Update**: Lua script performs atomic score update, rank calculation
5. **Response**: Client receives immediate response with new score and rank
6. **Async Persistence**: Database update queued for audit trail
7. **SSE Broadcast**: Real-time updates sent to all connected clients

### 3. Leaderboard Retrieval (Redis-First)

1. **Direct Redis Query**: Get top 10 from sorted set (O(log N + 10))
2. **Username Lookup**: Batch retrieve usernames from Redis hash
3. **Data Combination**: Merge scores with user information
4. **Fast Response**: Sub-millisecond response time from Redis

### 4. Performance Characteristics

#### Redis Operations Complexity:

- **Score Update**: O(log N) - Logarithmic time for sorted set operations
- **Get Top 10**: O(log N + 10) - Minimal overhead for range queries
- **Get User Rank**: O(log N) - Fast rank lookups
- **Rate Limiting**: O(log N) - Efficient sliding window implementation

#### SSE vs WebSocket Benefits:

- **Simpler Protocol**: HTTP-based, easier debugging and monitoring
- **Auto-Reconnection**: Built-in browser support for connection recovery
- **Better Firewall/Proxy Support**: Standard HTTP traffic
- **Lower Overhead**: No bidirectional complexity for unidirectional data

### 5. Resilience Features

- **Redis Fallback**: Automatic database fallback if Redis unavailable
- **Connection Recovery**: Browser handles SSE reconnection automatically
- **Graceful Degradation**: System continues with reduced performance if components fail
- **Audit Trail**: Complete logging maintained in persistent database

This architecture provides optimal performance for leaderboard operations while maintaining simplicity and reliability through SSE and Redis sorted sets.

````

## Redis Sorted Set Commands Reference

### Core Leaderboard Operations
```redis
# Add or update user score
ZADD leaderboard:global 1520 user123

# Get top 10 users with scores
ZREVRANGE leaderboard:global 0 9 WITHSCORES

# Get specific user's rank (0-based, highest score = rank 0)
ZREVRANK leaderboard:global user123

# Get user's current score
ZSCORE leaderboard:global user123

# Get total number of users
ZCARD leaderboard:global

# Get users in score range
ZREVRANGEBYSCORE leaderboard:global 1000 2000 WITHSCORES

# Remove user from leaderboard
ZREM leaderboard:global user123

# Increment user's score atomically
ZINCRBY leaderboard:global 100 user123
````

### Rate Limiting with Sliding Window

```redis
# Clean expired actions and add new one (sliding window)
EVAL "
  local key = KEYS[1]
  local now = ARGV[1]
  local window = ARGV[2]
  local limit = ARGV[3]
  local actionId = ARGV[4]

  -- Remove expired entries
  redis.call('ZREMRANGEBYSCORE', key, 0, now - window)

  -- Count current actions
  local current = redis.call('ZCARD', key)

  if current < limit then
    -- Add new action
    redis.call('ZADD', key, now, actionId)
    redis.call('EXPIRE', key, window / 1000)
    return current + 1
  else
    return -1  -- Rate limit exceeded
  end
" 1 rate_limit:user123 1634567890123 60000 10 action_uuid
```

### Atomic Score Update Lua Script

```lua
-- Atomic score update with rank tracking
local leaderboardKey = KEYS[1]
local userKey = KEYS[2]
local userId = ARGV[1]
local scoreIncrement = ARGV[2]
local username = ARGV[3]
local timestamp = ARGV[4]

-- Get current score and rank
local currentScore = redis.call('ZSCORE', leaderboardKey, userId) or 0
local oldRank = redis.call('ZREVRANK', leaderboardKey, userId)

-- Calculate new score
local newScore = currentScore + scoreIncrement

-- Update score in sorted set
redis.call('ZADD', leaderboardKey, newScore, userId)

-- Update user metadata
redis.call('HMSET', userKey,
  'username', username,
  'lastUpdate', timestamp,
  'currentScore', newScore
)

-- Get new rank
local newRank = redis.call('ZREVRANK', leaderboardKey, userId)

-- Return results
return {
  newScore,
  oldRank or -1,
  newRank,
  redis.call('ZCARD', leaderboardKey)
}
```
