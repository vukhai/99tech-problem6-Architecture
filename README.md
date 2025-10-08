# Live Scoreboard API Service Module

## Overview

This module provides a real-time scoreboard system that manages user scores, ensures secure score updates, and delivers live updates to connected clients. The system maintains a top 10 leaderboard with anti-fraud protection and real-time synchronization capabilities using Server-Sent Events (SSE) for optimal performance and Redis sorted sets for efficient ranking operations.

## Key Architectural Decisions

### Why SSE over WebSocket?

- **Simpler Implementation**: SSE provides unidirectional communication which is perfect for leaderboard updates
- **Better Browser Support**: Native browser support with automatic reconnection
- **Lower Overhead**: No need for bidirectional communication complexity
- **HTTP/2 Compatibility**: Works seamlessly with HTTP/2 multiplexing
- **Built-in Reconnection**: Automatic reconnection handling reduces client-side complexity

### Why Redis Sorted Sets for Rankings?

- **O(log N) Performance**: Extremely fast ranking operations using ZADD, ZREVRANGE
- **Atomic Operations**: Score updates and ranking retrieval are atomic
- **Memory Efficiency**: More efficient than storing full leaderboard in cache
- **Real-time Ranking**: Instant rank calculations without database queries
- **Scalability**: Can handle millions of users with consistent performance

## Features

- **Real-time Score Updates**: Live synchronization using Server-Sent Events
- **Top 10 Leaderboard**: Maintained in Redis sorted sets for O(log N) performance
- **Security & Anti-Fraud**: JWT-based authentication and action validation
- **SSE-based Broadcasting**: Efficient one-way communication for live updates
- **Redis-first Architecture**: Sorted sets for rankings, database for persistence
- **Rate Limiting**: Prevents abuse using Redis-based sliding window
- **Audit Trail**: Comprehensive logging of all score-related activities

## Architecture Components

### Core Services

1. **Score Management Service** (`ScoreService`)

   - Handles score calculations and updates
   - Manages Redis sorted set operations
   - Implements business logic for score validation

2. **Authentication Service** (`AuthService`)

   - JWT token validation
   - Action authorization
   - User identity verification

3. **SSE Manager** (`SSEManager`)

   - Manages Server-Sent Event connections
   - Broadcasts score updates to connected clients
   - Handles client connection lifecycle

4. **Redis Ranking Service** (`RedisRankingService`)

   - Manages Redis sorted sets for leaderboard
   - Provides O(log N) ranking operations
   - Handles score updates and rank calculations

5. **Anti-Fraud Service** (`AntiFraudService`)
   - Redis-based rate limiting using sliding window
   - Suspicious activity detection
   - Action validation logic

### Data Models

```typescript
interface User {
  id: string;
  username: string;
  currentScore: number;
  lastActionTimestamp: Date;
  actionCount: number;
}

interface ScoreUpdate {
  userId: string;
  actionType: string;
  scoreIncrement: number;
  timestamp: Date;
  clientHash: string;
}

interface LeaderboardEntry {
  rank: number;
  userId: string;
  username: string;
  score: number;
}

interface SSEMessage {
  type: "leaderboard_update" | "score_update" | "rank_change";
  data: any;
  timestamp: string;
}
```

## API Endpoints

### REST Endpoints

#### GET /api/v1/leaderboard

**Description**: Retrieve current top 10 leaderboard from Redis sorted set
**Authentication**: Optional (for personalized ranking)

**Response**:

```json
{
  "success": true,
  "data": {
    "leaderboard": [
      {
        "rank": 1,
        "userId": "user123",
        "username": "PlayerOne",
        "score": 15420
      }
    ],
    "lastUpdated": "2024-01-15T10:30:00Z",
    "source": "redis"
  }
}
```

#### POST /api/v1/score/update

**Description**: Update user score after completing an action
**Authentication**: Required (JWT Bearer token)

**Request Body**:

```json
{
  "actionType": "level_complete",
  "actionData": {
    "levelId": "level_5",
    "timeCompleted": 120,
    "perfectScore": true
  },
  "clientHash": "sha256_hash_of_action_data"
}
```

**Response**:

```json
{
  "success": true,
  "data": {
    "newScore": 1250,
    "scoreIncrement": 100,
    "newRank": 7,
    "previousRank": 9,
    "redisOperationTime": "2ms"
  }
}
```

### SSE Endpoint

#### GET /api/v1/events/leaderboard

**Description**: Server-Sent Events stream for real-time leaderboard updates
**Authentication**: JWT token via query parameter or Authorization header
**Content-Type**: `text/event-stream`

**Connection Example**:

```javascript
const eventSource = new EventSource(
  "/api/v1/events/leaderboard?token=jwt_token_here"
);

eventSource.onmessage = function (event) {
  const data = JSON.parse(event.data);
  updateLeaderboard(data);
};
```

**SSE Message Examples**:

```
// Leaderboard update
event: leaderboard_update
data: {"leaderboard":[{"rank":1,"userId":"user123","username":"Player1","score":1540}],"timestamp":"2024-01-15T10:30:00Z"}

// Individual score update
event: score_update
data: {"userId":"user456","newScore":1200,"increment":50,"newRank":5,"previousRank":7,"timestamp":"2024-01-15T10:30:01Z"}

// Rank change notification
event: rank_change
data: {"userId":"user789","oldRank":3,"newRank":2,"scoreChange":100,"timestamp":"2024-01-15T10:30:02Z"}

// Heartbeat to keep connection alive
event: heartbeat
data: {"timestamp":"2024-01-15T10:30:30Z"}
```

## Redis Architecture

### Sorted Sets Structure

#### Primary Leaderboard

```
Key: "leaderboard:global"
Type: Sorted Set
Members: userId
Scores: user's total score
```

**Redis Operations**:

```redis
# Add/Update user score
ZADD leaderboard:global 1520 user123

# Get top 10 with ranks
ZREVRANGE leaderboard:global 0 9 WITHSCORES

# Get user's rank (0-based)
ZREVRANK leaderboard:global user123

# Get user's score
ZSCORE leaderboard:global user123

# Get users count
ZCARD leaderboard:global
```

#### Rate Limiting with Sliding Window

```
Key: "rate_limit:{userId}:{window}"
Type: Sorted Set
Members: actionId (timestamp + uuid)
Scores: timestamp
```

**Rate Limiting Implementation**:

```redis
# Clean old entries and add new action
MULTI
ZREMRANGEBYSCORE rate_limit:user123:60 0 (current_timestamp - 60000)
ZADD rate_limit:user123:60 current_timestamp action_id
ZCARD rate_limit:user123:60
EXPIRE rate_limit:user123:60 60
EXEC
```

#### User Data Cache

```
Key: "user:{userId}"
Type: Hash
Fields: username, lastActionTimestamp, actionCount
```

### Redis Performance Optimizations

1. **Pipeline Operations**: Batch multiple Redis commands
2. **Lua Scripts**: Atomic operations for complex score updates
3. **Connection Pooling**: Efficient Redis connection management
4. **Memory Optimization**: Set appropriate TTL for temporary data

## Implementation Flow

### Score Update Process with Redis

1. **Client Action Completion**

   - User completes an action in the frontend
   - Client calculates action hash for verification
   - Client sends POST request to `/api/v1/score/update`

2. **Server Validation**

   - Validate JWT token and extract user identity
   - Check rate limiting using Redis sorted set sliding window
   - Verify action data and client hash
   - Calculate legitimate score increment

3. **Redis Operations** (Atomic using Lua script)

   ```lua
   -- Lua script for atomic score update
   local userId = ARGV[1]
   local scoreIncrement = ARGV[2]
   local username = ARGV[3]

   -- Get current score and rank
   local currentScore = redis.call('ZSCORE', 'leaderboard:global', userId) or 0
   local oldRank = redis.call('ZREVRANK', 'leaderboard:global', userId)

   -- Update score
   local newScore = currentScore + scoreIncrement
   redis.call('ZADD', 'leaderboard:global', newScore, userId)

   -- Update user data
   redis.call('HSET', 'user:' .. userId, 'username', username, 'lastUpdate', ARGV[4])

   -- Get new rank
   local newRank = redis.call('ZREVRANK', 'leaderboard:global', userId)

   return {newScore, oldRank, newRank}
   ```

4. **Database Persistence** (Async)

   - Queue database update for persistence
   - Log score change for audit trail
   - Handle database operations asynchronously

5. **SSE Broadcasting**
   - Determine affected clients (top 10 changes)
   - Prepare SSE messages for different event types
   - Broadcast to connected clients via SSE

### SSE Connection Management

```typescript
class SSEManager {
  private connections: Map<string, SSEConnection> = new Map();

  addConnection(userId: string, response: Response) {
    const connection = new SSEConnection(userId, response);
    this.connections.set(userId, connection);

    // Send initial leaderboard data
    this.sendLeaderboard(userId);

    // Setup heartbeat
    connection.startHeartbeat();
  }

  broadcastLeaderboardUpdate(leaderboard: LeaderboardEntry[]) {
    const message = {
      type: "leaderboard_update",
      data: { leaderboard },
      timestamp: new Date().toISOString(),
    };

    this.connections.forEach((conn) => {
      conn.send("leaderboard_update", message);
    });
  }

  sendScoreUpdate(userId: string, scoreData: any) {
    const connection = this.connections.get(userId);
    if (connection) {
      connection.send("score_update", {
        type: "score_update",
        data: scoreData,
        timestamp: new Date().toISOString(),
      });
    }
  }
}
```

## Database Schema (Persistence Layer)

### Users Table

```sql
CREATE TABLE users (
    id VARCHAR(36) PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    current_score BIGINT DEFAULT 0,
    last_action_timestamp TIMESTAMP,
    total_actions INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_users_score (current_score DESC),
    INDEX idx_users_username (username)
);
```

### Score Updates Log (Audit Trail)

```sql
CREATE TABLE score_updates (
    id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR(36) NOT NULL,
    action_type VARCHAR(50) NOT NULL,
    score_increment INT NOT NULL,
    previous_score BIGINT NOT NULL,
    new_score BIGINT NOT NULL,
    previous_rank INT,
    new_rank INT,
    client_hash VARCHAR(64),
    ip_address VARCHAR(45),
    user_agent TEXT,
    redis_operation_time_ms INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_score_updates_user_time (user_id, created_at),
    INDEX idx_score_updates_time (created_at)
);
```

## Configuration

### Environment Variables

```env
# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=scoreboard_db
DB_USER=api_user
DB_PASSWORD=secure_password

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=redis_password
REDIS_DB=0
REDIS_POOL_SIZE=10

# JWT Configuration
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRATION=24h

# Rate Limiting (Redis-based)
RATE_LIMIT_WINDOW=60000  # 1 minute in milliseconds
RATE_LIMIT_MAX_ACTIONS=10

# SSE Configuration
SSE_HEARTBEAT_INTERVAL=30000  # 30 seconds
SSE_CONNECTION_TIMEOUT=300000  # 5 minutes
SSE_MAX_CONNECTIONS_PER_USER=3

# Anti-Fraud Settings
MAX_SCORE_INCREMENT_PER_ACTION=1000
SUSPICIOUS_ACTIVITY_THRESHOLD=5

# Redis Keys
REDIS_LEADERBOARD_KEY=leaderboard:global
REDIS_USER_PREFIX=user:
REDIS_RATE_LIMIT_PREFIX=rate_limit:
```

## Performance Comparison: SSE vs WebSocket

| Aspect                    | SSE                           | WebSocket                           |
| ------------------------- | ----------------------------- | ----------------------------------- |
| **Complexity**            | Low (HTTP-based)              | High (Custom protocol)              |
| **Browser Support**       | Excellent with auto-reconnect | Good but requires manual handling   |
| **Overhead**              | Lower (HTTP headers only)     | Higher (Frame overhead)             |
| **Proxy/Firewall**        | Better (HTTP/HTTPS)           | Can be problematic                  |
| **Use Case Fit**          | Perfect (one-way updates)     | Overkill (bidirectional not needed) |
| **Connection Management** | Automatic                     | Manual                              |
| **Resource Usage**        | Lower                         | Higher                              |

## Performance Comparison: Redis vs Database Rankings

| Operation              | Redis Sorted Set  | Database Query          |
| ---------------------- | ----------------- | ----------------------- |
| **Add/Update Score**   | O(log N)          | O(log N) + disk I/O     |
| **Get Top 10**         | O(log N + 10)     | O(N log N) with sorting |
| **Get User Rank**      | O(log N)          | O(N) full table scan    |
| **Memory Usage**       | RAM-based         | Disk + buffer pool      |
| **Concurrent Updates** | Atomic operations | Lock contention         |
| **Latency**            | Sub-millisecond   | 10-100ms                |

## Security Measures

### 1. Authentication & Authorization

- **JWT Tokens**: All score update requests require valid JWT authentication
- **SSE Authentication**: Token validation for SSE connections
- **Token Validation**: Verify token signature, expiration, and user permissions

### 2. Anti-Fraud Protection (Redis-Enhanced)

- **Sliding Window Rate Limiting**: Redis sorted sets for precise rate limiting
- **Action Validation**: Server-side validation of action legitimacy
- **Redis-based Anomaly Detection**: Track suspicious patterns in real-time
- **Distributed Rate Limiting**: Consistent limits across multiple server instances

### 3. Data Integrity

- **Atomic Redis Operations**: Lua scripts ensure consistency
- **Server-Side Score Calculation**: Never trust client-provided scores
- **Dual Persistence**: Redis for speed, database for durability
- **Audit Trail**: Complete logging with Redis operation metrics

## Error Handling

### SSE Error Handling

```javascript
// Client-side SSE error handling
const eventSource = new EventSource("/api/v1/events/leaderboard?token=" + jwt);

eventSource.onerror = function (event) {
  console.log("SSE connection error:", event);
  // Browser will automatically attempt to reconnect
};

eventSource.addEventListener("error", function (event) {
  if (event.readyState === EventSource.CLOSED) {
    console.log("SSE connection closed by server");
    // Handle authentication expiry or server shutdown
  }
});
```

### Redis Fallback Strategy

```typescript
class ScoreService {
  async updateScore(
    userId: string,
    increment: number
  ): Promise<ScoreUpdateResult> {
    try {
      // Primary: Update Redis sorted set
      const result = await this.redisRankingService.updateScore(
        userId,
        increment
      );

      // Async: Persist to database
      this.persistScoreUpdate(userId, increment, result);

      return result;
    } catch (redisError) {
      console.error("Redis operation failed:", redisError);

      // Fallback: Direct database operation
      return await this.databaseService.updateScore(userId, increment);
    }
  }
}
```

## Monitoring & Logging

### Redis-specific Metrics

- Redis memory usage and key count
- Sorted set operation latencies
- Redis connection pool status
- Rate limiting trigger frequency

### SSE-specific Metrics

- Active SSE connection count
- SSE message delivery success rate
- Connection duration and reconnection frequency
- SSE endpoint response times

## Testing Strategy

### Redis Testing

- Sorted set operation performance tests
- Concurrent score update scenarios
- Redis failover and recovery testing
- Memory usage optimization tests

### SSE Testing

- Connection stability under load
- Message delivery reliability
- Browser compatibility testing
- Network interruption recovery

## Additional Improvements & Recommendations

### 1. Redis Optimizations

- **Redis Cluster**: Horizontal scaling for massive user bases
- **Read Replicas**: Separate read/write operations
- **Memory Optimization**: Use Redis modules for specialized data types
- **Persistence Strategy**: Configure RDB + AOF for optimal durability

### 2. SSE Enhancements

- **Event Filtering**: Allow clients to subscribe to specific event types
- **Compression**: Gzip compression for SSE streams
- **Custom Reconnection**: Implement custom reconnection logic with exponential backoff
- **Message Acknowledgment**: Optional delivery confirmation for critical updates

### 3. Advanced Features

- **Geographic Leaderboards**: Regional rankings using Redis geo-spatial features
- **Time-based Leaderboards**: Daily/weekly/monthly rankings
- **Spectator Mode**: Read-only SSE connections for observers
- **Leaderboard History**: Track ranking changes over time

### 4. Operational Excellence

- **Redis Monitoring**: Comprehensive Redis performance monitoring
- **SSE Analytics**: Track connection patterns and user engagement
- **Capacity Planning**: Predict Redis memory and SSE connection requirements
- **Disaster Recovery**: Redis backup and restoration procedures

This specification leverages the strengths of both SSE and Redis sorted sets to create a more efficient, scalable, and maintainable live scoreboard system. The architecture provides better performance characteristics while reducing complexity compared to WebSocket and database-only approaches.
