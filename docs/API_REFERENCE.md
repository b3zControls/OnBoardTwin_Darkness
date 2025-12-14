# OnBoardTwin_Darkness API Reference

## Overview

The OnBoardTwin_Darkness API provides programmatic access to all system functionality via RESTful endpoints. This document describes the available endpoints, request/response formats, and authentication methods.

## Base URL

```
http://localhost:8080/api/v1
```

For production deployments, replace `localhost:8080` with your server address.

## Authentication

### API Key Authentication

Include your API key in the request header:

```http
Authorization: Bearer YOUR_API_KEY
```

### Obtaining an API Key

1. Login to OnBoardTwin_Darkness web interface
2. Navigate to Settings → API Keys
3. Click "Generate New API Key"
4. Copy and securely store the key

![API Key Generation](images/api-key-generation.png)
*Figure 1: Generating an API key*

### Example Request

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  http://localhost:8080/api/v1/health
```

## Rate Limiting

- **Default**: 100 requests per minute per API key
- **Burst**: Up to 20 requests per second
- **Headers**: Rate limit info included in response headers

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1639478400
```

---

## Endpoints

### Health Check

Check system health and status.

**Endpoint**: `GET /api/v1/health`

**Authentication**: Not required

**Response**:
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime": 3600,
  "timestamp": "2025-12-14T13:47:30Z"
}
```

**Status Codes**:
- `200 OK`: System is healthy
- `503 Service Unavailable`: System is unhealthy

---

### Connections

Manage device connections.

#### List Connections

**Endpoint**: `GET /api/v1/connections`

**Parameters**:
- `status` (optional): Filter by status (connected, disconnected, connecting)
- `type` (optional): Filter by connection type
- `limit` (optional): Number of results (default: 50)
- `offset` (optional): Pagination offset

**Response**:
```json
{
  "connections": [
    {
      "id": "conn-001",
      "name": "Pump Station 1",
      "type": "mqtt",
      "host": "192.168.1.100",
      "port": 1883,
      "status": "connected",
      "last_seen": "2025-12-14T13:45:00Z",
      "created_at": "2025-12-01T10:00:00Z"
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

#### Get Connection Details

**Endpoint**: `GET /api/v1/connections/{id}`

**Response**:
```json
{
  "id": "conn-001",
  "name": "Pump Station 1",
  "type": "mqtt",
  "host": "192.168.1.100",
  "port": 1883,
  "status": "connected",
  "last_seen": "2025-12-14T13:45:00Z",
  "metrics": {
    "messages_received": 1500,
    "messages_sent": 300,
    "errors": 2,
    "uptime": 86400
  }
}
```

#### Create Connection

**Endpoint**: `POST /api/v1/connections`

**Request Body**:
```json
{
  "name": "New Device",
  "type": "http",
  "host": "192.168.1.200",
  "port": 8080,
  "credentials": {
    "username": "admin",
    "password": "secure_password"
  },
  "config": {
    "poll_interval": 5,
    "timeout": 30
  }
}
```

**Response**:
```json
{
  "id": "conn-002",
  "name": "New Device",
  "status": "connecting",
  "created_at": "2025-12-14T13:47:30Z"
}
```

**Status Codes**:
- `201 Created`: Connection created successfully
- `400 Bad Request`: Invalid parameters
- `409 Conflict`: Connection already exists

#### Update Connection

**Endpoint**: `PUT /api/v1/connections/{id}`

**Request Body**: Same as create, all fields optional

**Response**:
```json
{
  "id": "conn-001",
  "name": "Updated Name",
  "status": "connected",
  "updated_at": "2025-12-14T13:50:00Z"
}
```

#### Delete Connection

**Endpoint**: `DELETE /api/v1/connections/{id}`

**Response**:
```json
{
  "message": "Connection deleted successfully",
  "id": "conn-001"
}
```

#### Test Connection

**Endpoint**: `POST /api/v1/connections/{id}/test`

**Response**:
```json
{
  "success": true,
  "message": "Connection successful",
  "latency_ms": 45
}
```

---

### Data

Retrieve and query time-series data.

#### Query Data

**Endpoint**: `GET /api/v1/data`

**Parameters**:
- `source` (required): Connection ID or data source
- `metric` (required): Metric name
- `start` (required): Start timestamp (ISO 8601)
- `end` (required): End timestamp (ISO 8601)
- `aggregation` (optional): Aggregation method (avg, min, max, sum)
- `interval` (optional): Aggregation interval (e.g., "1m", "5m", "1h")

**Example**:
```bash
GET /api/v1/data?source=conn-001&metric=temperature&start=2025-12-14T00:00:00Z&end=2025-12-14T23:59:59Z&aggregation=avg&interval=1h
```

**Response**:
```json
{
  "source": "conn-001",
  "metric": "temperature",
  "data": [
    {
      "timestamp": "2025-12-14T00:00:00Z",
      "value": 23.5
    },
    {
      "timestamp": "2025-12-14T01:00:00Z",
      "value": 24.1
    }
  ],
  "count": 24,
  "aggregation": "avg",
  "interval": "1h"
}
```

#### Write Data

**Endpoint**: `POST /api/v1/data`

**Request Body**:
```json
{
  "source": "conn-001",
  "data": [
    {
      "metric": "temperature",
      "value": 25.3,
      "timestamp": "2025-12-14T13:47:30Z",
      "tags": {
        "location": "room-1",
        "sensor": "temp-01"
      }
    }
  ]
}
```

**Response**:
```json
{
  "written": 1,
  "errors": 0
}
```

---

### Alerts

Manage alerts and notifications.

#### List Alerts

**Endpoint**: `GET /api/v1/alerts`

**Parameters**:
- `status` (optional): Filter by status (active, acknowledged, resolved)
- `priority` (optional): Filter by priority (critical, high, medium, low, info)
- `start` (optional): Start date filter
- `end` (optional): End date filter
- `limit` (optional): Results limit
- `offset` (optional): Pagination offset

**Response**:
```json
{
  "alerts": [
    {
      "id": "alert-001",
      "title": "High Temperature Detected",
      "message": "Temperature exceeded threshold of 80°C",
      "priority": "critical",
      "status": "active",
      "source": "conn-001",
      "metric": "temperature",
      "value": 85.3,
      "threshold": 80.0,
      "created_at": "2025-12-14T13:30:00Z",
      "acknowledged": false
    }
  ],
  "total": 1
}
```

#### Get Alert Details

**Endpoint**: `GET /api/v1/alerts/{id}`

**Response**: Single alert object with full details

#### Acknowledge Alert

**Endpoint**: `POST /api/v1/alerts/{id}/acknowledge`

**Request Body**:
```json
{
  "note": "Investigating the issue"
}
```

**Response**:
```json
{
  "id": "alert-001",
  "status": "acknowledged",
  "acknowledged_at": "2025-12-14T13:47:30Z",
  "acknowledged_by": "admin"
}
```

#### Create Alert Rule

**Endpoint**: `POST /api/v1/alerts/rules`

**Request Body**:
```json
{
  "name": "High Temperature Alert",
  "description": "Alert when temperature exceeds threshold",
  "source": "conn-001",
  "metric": "temperature",
  "condition": "greater_than",
  "threshold": 80.0,
  "priority": "critical",
  "notification_channels": ["email", "in-app"],
  "enabled": true
}
```

**Response**:
```json
{
  "id": "rule-001",
  "name": "High Temperature Alert",
  "enabled": true,
  "created_at": "2025-12-14T13:47:30Z"
}
```

---

### Dashboards

Manage dashboard configurations.

#### List Dashboards

**Endpoint**: `GET /api/v1/dashboards`

**Response**:
```json
{
  "dashboards": [
    {
      "id": "dash-001",
      "name": "Operations Dashboard",
      "description": "Main operations monitoring",
      "widgets": 8,
      "created_at": "2025-12-01T10:00:00Z",
      "updated_at": "2025-12-14T12:00:00Z"
    }
  ]
}
```

#### Get Dashboard Configuration

**Endpoint**: `GET /api/v1/dashboards/{id}`

**Response**:
```json
{
  "id": "dash-001",
  "name": "Operations Dashboard",
  "layout": {
    "widgets": [
      {
        "id": "widget-001",
        "type": "chart",
        "position": {"x": 0, "y": 0},
        "size": {"width": 6, "height": 4},
        "config": {
          "source": "conn-001",
          "metric": "temperature",
          "chart_type": "line"
        }
      }
    ]
  }
}
```

#### Create Dashboard

**Endpoint**: `POST /api/v1/dashboards`

**Request Body**:
```json
{
  "name": "New Dashboard",
  "description": "Custom dashboard for monitoring",
  "layout": {
    "widgets": []
  }
}
```

#### Export Dashboard

**Endpoint**: `GET /api/v1/dashboards/{id}/export`

**Response**: JSON file download with complete dashboard configuration

#### Import Dashboard

**Endpoint**: `POST /api/v1/dashboards/import`

**Request**: Multipart form data with JSON file

---

### System

System configuration and management.

#### Get System Info

**Endpoint**: `GET /api/v1/system/info`

**Response**:
```json
{
  "version": "1.0.0",
  "build": "2025-12-01-abc123",
  "platform": "linux",
  "uptime": 3600,
  "memory": {
    "total": 8589934592,
    "used": 2147483648,
    "percent": 25
  },
  "cpu": {
    "cores": 4,
    "usage_percent": 35
  },
  "disk": {
    "total": 107374182400,
    "used": 21474836480,
    "percent": 20
  }
}
```

#### Get Configuration

**Endpoint**: `GET /api/v1/system/config`

**Response**: Current system configuration (sensitive values redacted)

#### Update Configuration

**Endpoint**: `PUT /api/v1/system/config`

**Request Body**: Configuration object with values to update

---

### Users

User management (requires admin privileges).

#### List Users

**Endpoint**: `GET /api/v1/users`

**Response**:
```json
{
  "users": [
    {
      "id": "user-001",
      "username": "admin",
      "email": "admin@example.com",
      "role": "administrator",
      "created_at": "2025-12-01T10:00:00Z",
      "last_login": "2025-12-14T13:00:00Z"
    }
  ]
}
```

#### Create User

**Endpoint**: `POST /api/v1/users`

**Request Body**:
```json
{
  "username": "operator1",
  "email": "operator1@example.com",
  "password": "secure_password",
  "role": "operator"
}
```

#### Update User

**Endpoint**: `PUT /api/v1/users/{id}`

#### Delete User

**Endpoint**: `DELETE /api/v1/users/{id}`

---

## WebSocket API

For real-time data streaming.

### Connection

```javascript
const ws = new WebSocket('ws://localhost:8080/api/v1/stream');

ws.onopen = () => {
  // Authenticate
  ws.send(JSON.stringify({
    type: 'auth',
    token: 'YOUR_API_KEY'
  }));
  
  // Subscribe to data
  ws.send(JSON.stringify({
    type: 'subscribe',
    source: 'conn-001',
    metrics: ['temperature', 'pressure']
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};
```

### Message Format

**Subscribe**:
```json
{
  "type": "subscribe",
  "source": "conn-001",
  "metrics": ["temperature", "pressure"]
}
```

**Data Message**:
```json
{
  "type": "data",
  "source": "conn-001",
  "metric": "temperature",
  "value": 25.3,
  "timestamp": "2025-12-14T13:47:30Z"
}
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_PARAMETER",
    "message": "Missing required parameter: source",
    "details": {
      "parameter": "source",
      "expected": "string"
    }
  }
}
```

### Common Error Codes

- `UNAUTHORIZED`: Authentication failed or missing
- `FORBIDDEN`: Insufficient permissions
- `NOT_FOUND`: Resource not found
- `INVALID_PARAMETER`: Invalid request parameters
- `CONFLICT`: Resource already exists
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `INTERNAL_ERROR`: Server error

### HTTP Status Codes

- `200 OK`: Success
- `201 Created`: Resource created
- `204 No Content`: Success with no response body
- `400 Bad Request`: Invalid request
- `401 Unauthorized`: Authentication required
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `409 Conflict`: Resource conflict
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server error
- `503 Service Unavailable`: Service unavailable

---

## SDK and Client Libraries

### Official SDKs

- **Python**: `pip install onboardtwin-darkness`
- **JavaScript/Node.js**: `npm install onboardtwin-darkness`
- **Go**: `go get github.com/b3zControls/onboardtwin-darkness-go`

### Python Example

```python
from onboardtwin import Client

client = Client(
    base_url='http://localhost:8080',
    api_key='YOUR_API_KEY'
)

# Get connections
connections = client.connections.list()

# Query data
data = client.data.query(
    source='conn-001',
    metric='temperature',
    start='2025-12-14T00:00:00Z',
    end='2025-12-14T23:59:59Z'
)

# Create alert rule
rule = client.alerts.create_rule(
    name='High Temp Alert',
    source='conn-001',
    metric='temperature',
    condition='greater_than',
    threshold=80.0,
    priority='critical'
)
```

### JavaScript Example

```javascript
const OnBoardTwin = require('onboardtwin-darkness');

const client = new OnBoardTwin({
  baseURL: 'http://localhost:8080',
  apiKey: 'YOUR_API_KEY'
});

// Get connections
const connections = await client.connections.list();

// Subscribe to real-time data
client.stream.subscribe({
  source: 'conn-001',
  metrics: ['temperature'],
  onData: (data) => {
    console.log('Temperature:', data.value);
  }
});
```

---

## Versioning

The API uses semantic versioning. The current version is included in the URL path (`/api/v1`).

**Breaking changes** result in a new major version (e.g., `/api/v2`). Older versions are supported for at least 12 months after a new major version release.

---

## Additional Resources

- [User Guide](USER_GUIDE.md)
- [Installation Guide](INSTALLATION.md)
- [GitHub Repository](https://github.com/b3zControls/OnBoardTwin_Darkness)
- [Community Forum](https://github.com/b3zControls/OnBoardTwin_Darkness/discussions)

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Maintained by**: b3zControls Documentation Team
