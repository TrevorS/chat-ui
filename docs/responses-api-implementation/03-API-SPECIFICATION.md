# API Specification: Responses API Chat-UI

> **Version**: 1.0.0
> **Last Updated**: 2025-11-20

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Endpoints](#endpoints)
4. [Data Formats](#data-formats)
5. [Error Handling](#error-handling)
6. [Examples](#examples)

---

## Overview

This API specification defines the HTTP endpoints for the Responses API-first chat UI. The API follows RESTful principles with streaming support for real-time responses.

### Base URL

```
Development: http://localhost:3000
Production: https://your-domain.com
```

### Content Types

- **Requests**: `application/json`
- **Responses**:
  - Standard: `application/json`
  - Streaming: `application/x-ndjson` (newline-delimited JSON)

---

## Authentication

### Session-Based Authentication

All conversation endpoints require either:
- Valid session cookie (for anonymous users)
- User authentication (for registered users)

**Headers**:
```http
Cookie: session=<session_id>
```

OR

```http
Authorization: Bearer <user_token>
```

**Response on auth failure**:
```json
{
  "status": 401,
  "message": "Unauthorized"
}
```

---

## Endpoints

### 1. Create Response

Create a new response in a conversation.

#### Request

```http
POST /conversation/{conversationId}/respond
Content-Type: application/json
```

**Path Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `conversationId` | string | MongoDB ObjectId of conversation |

**Request Body**:

```typescript
{
  input: string;                    // User's message (required)
  files?: Array<{                   // Optional file attachments
    type: 'hash' | 'base64';
    name: string;
    value: string;
    mime: string;
  }>;
  previous_response_id?: string;    // Continue from this response
  branch_from_response_id?: string; // Create branch from this response
  temperature?: number;             // 0.0 - 2.0 (default: 0.7)
}
```

**Constraints**:
- `input`: 1-10,000 characters
- `temperature`: 0.0 - 2.0
- Cannot set both `previous_response_id` AND `branch_from_response_id`

#### Response

```http
200 OK
Content-Type: application/x-ndjson
```

**Streaming Format**: Newline-delimited JSON (NDJSON)

Each line is a `MessageUpdate` object:

```typescript
type MessageUpdate =
  | MessageStatusUpdate
  | MessageReasoningUpdate
  | MessageStreamUpdate
  | MessageFinalAnswerUpdate;
```

**Event Types**:

1. **Started**:
```json
{"type":"status","status":"started"}
```

2. **Reasoning** (analysis channel):
```json
{"type":"reasoning","subtype":"stream","token":"Let me think about this..."}
```

3. **Content** (final channel):
```json
{"type":"stream","token":"The answer is"}
```

4. **Channel Switch**:
```json
{"type":"reasoning","subtype":"status","status":"Generating response..."}
```

5. **Final Answer**:
```json
{"type":"finalAnswer","text":"The answer is 4.","interrupted":false}
```

6. **Finished**:
```json
{"type":"status","status":"finished"}
```

7. **Error**:
```json
{"type":"status","status":"error","message":"Error description"}
```

#### Example

**Request**:
```bash
curl -X POST http://localhost:3000/conversation/654abc123/respond \
  -H "Content-Type: application/json" \
  -H "Cookie: session=xyz" \
  --data '{
    "input": "What is 2+2?",
    "temperature": 0.7
  }'
```

**Response Stream**:
```
{"type":"status","status":"started"}
{"type":"reasoning","subtype":"stream","token":"This"}
{"type":"reasoning","subtype":"stream","token":" is"}
{"type":"reasoning","subtype":"stream","token":" a"}
{"type":"reasoning","subtype":"stream","token":" simple"}
{"type":"reasoning","subtype":"stream","token":" arithmetic"}
{"type":"reasoning","subtype":"stream","token":" question."}
{"type":"reasoning","subtype":"status","status":"Generating response..."}
{"type":"stream","token":"The"}
{"type":"stream","token":" answer"}
{"type":"stream","token":" is"}
{"type":"stream","token":" 4"}
{"type":"stream","token":"."}
{"type":"finalAnswer","text":"The answer is 4.","interrupted":false}
{"type":"status","status":"finished"}
```

---

### 2. Retrieve Response

Get details of a specific response.

#### Request

```http
GET /conversation/{conversationId}/response/{responseId}
```

**Path Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `conversationId` | string | MongoDB ObjectId of conversation |
| `responseId` | string | Response ID (e.g., `resp_abc123`) |

#### Response

```http
200 OK
Content-Type: application/json
```

**Body**:

```typescript
{
  responseId: string;
  previousResponseId?: string;
  userInput: string;
  userFiles?: ResponseFile[];
  userMessageId: string;
  assistantAnalysis?: string;
  assistantFinal: string;
  assistantMessageId: string;
  model: string;
  status: 'in_progress' | 'completed' | 'failed' | 'interrupted';
  created: string;  // ISO 8601
  updated: string;  // ISO 8601
  usage?: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };
  stopReason?: 'return' | 'end' | 'length' | 'stop';
  reasoningEffort?: 'low' | 'medium' | 'high';
}
```

#### Example

**Request**:
```bash
curl http://localhost:3000/conversation/654abc123/response/resp_xyz789 \
  -H "Cookie: session=xyz"
```

**Response**:
```json
{
  "responseId": "resp_xyz789",
  "previousResponseId": "resp_abc123",
  "userInput": "What is 2+2?",
  "userMessageId": "msg_user_001",
  "assistantAnalysis": "This is a simple arithmetic question about basic addition.",
  "assistantFinal": "The answer is 4.",
  "assistantMessageId": "msg_asst_001",
  "model": "gpt-oss-120b",
  "status": "completed",
  "created": "2025-11-20T10:00:00.000Z",
  "updated": "2025-11-20T10:00:02.000Z",
  "usage": {
    "promptTokens": 45,
    "completionTokens": 12,
    "totalTokens": 57
  },
  "stopReason": "return",
  "reasoningEffort": "medium"
}
```

---

### 3. Get Conversation

Retrieve conversation details and response chain.

#### Request

```http
GET /conversation/{conversationId}
```

**Query Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `leafId` | string | Optional: View from specific response (default: currentResponseId) |

#### Response

```http
200 OK
Content-Type: application/json
```

**Body**:

```typescript
{
  _id: string;
  model: string;
  title: string;
  responseNodes: ResponseNode[];
  currentResponseId?: string;
  rootResponseId?: string;
  systemMessage?: string;
  reasoningEffort: 'low' | 'medium' | 'high';
  createdAt: string;
  updatedAt: string;
}
```

#### Example

**Request**:
```bash
curl http://localhost:3000/conversation/654abc123 \
  -H "Cookie: session=xyz"
```

**Response**:
```json
{
  "_id": "654abc123",
  "model": "gpt-oss-120b",
  "title": "Math Questions",
  "responseNodes": [
    {
      "responseId": "resp_1",
      "userInput": "Hello",
      "assistantFinal": "Hi there!",
      "status": "completed"
    },
    {
      "responseId": "resp_2",
      "previousResponseId": "resp_1",
      "userInput": "What's 2+2?",
      "assistantFinal": "The answer is 4.",
      "status": "completed"
    }
  ],
  "currentResponseId": "resp_2",
  "rootResponseId": "resp_1",
  "systemMessage": "You are a helpful assistant.",
  "reasoningEffort": "medium",
  "createdAt": "2025-11-20T09:00:00.000Z",
  "updatedAt": "2025-11-20T10:00:02.000Z"
}
```

---

### 4. Create Conversation

Create a new conversation.

#### Request

```http
POST /conversations
Content-Type: application/json
```

**Request Body**:

```typescript
{
  model: string;                           // 'gpt-oss-120b'
  title?: string;                          // Optional title
  systemMessage?: string;                  // Optional system message
  reasoningEffort?: 'low' | 'medium' | 'high';  // Default: 'medium'
}
```

#### Response

```http
201 Created
Content-Type: application/json
Location: /conversation/{conversationId}
```

**Body**:

```typescript
{
  _id: string;
  model: string;
  title: string;
  responseNodes: [];
  systemMessage?: string;
  reasoningEffort: string;
  createdAt: string;
  updatedAt: string;
}
```

#### Example

**Request**:
```bash
curl -X POST http://localhost:3000/conversations \
  -H "Content-Type: application/json" \
  -H "Cookie: session=xyz" \
  --data '{
    "model": "gpt-oss-120b",
    "title": "New Chat",
    "reasoningEffort": "high"
  }'
```

**Response**:
```json
{
  "_id": "654abc456",
  "model": "gpt-oss-120b",
  "title": "New Chat",
  "responseNodes": [],
  "reasoningEffort": "high",
  "createdAt": "2025-11-20T11:00:00.000Z",
  "updatedAt": "2025-11-20T11:00:00.000Z"
}
```

---

### 5. List Conversations

Get all conversations for current user.

#### Request

```http
GET /conversations
```

**Query Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | number | Max conversations to return (default: 20) |
| `offset` | number | Pagination offset (default: 0) |

#### Response

```http
200 OK
Content-Type: application/json
```

**Body**:

```typescript
{
  conversations: Array<{
    _id: string;
    model: string;
    title: string;
    updatedAt: string;
  }>;
  total: number;
}
```

#### Example

**Request**:
```bash
curl "http://localhost:3000/conversations?limit=10" \
  -H "Cookie: session=xyz"
```

**Response**:
```json
{
  "conversations": [
    {
      "_id": "654abc123",
      "model": "gpt-oss-120b",
      "title": "Math Questions",
      "updatedAt": "2025-11-20T10:00:02.000Z"
    },
    {
      "_id": "654abc456",
      "model": "gpt-oss-120b",
      "title": "New Chat",
      "updatedAt": "2025-11-20T11:00:00.000Z"
    }
  ],
  "total": 2
}
```

---

### 6. Update Conversation

Update conversation settings.

#### Request

```http
PATCH /conversation/{conversationId}
Content-Type: application/json
```

**Request Body**:

```typescript
{
  title?: string;
  systemMessage?: string;
  reasoningEffort?: 'low' | 'medium' | 'high';
}
```

#### Response

```http
200 OK
Content-Type: application/json
```

**Body**: Updated conversation object

---

### 7. Delete Conversation

Delete a conversation and all its responses.

#### Request

```http
DELETE /conversation/{conversationId}
```

#### Response

```http
204 No Content
```

---

## Data Formats

### MessageUpdate Types

#### 1. Status Update

```typescript
{
  type: 'status';
  status: 'started' | 'error' | 'finished' | 'keepAlive';
  message?: string;        // For errors
  statusCode?: number;     // HTTP status code for errors
}
```

#### 2. Stream Update (Final Channel)

```typescript
{
  type: 'stream';
  token: string;           // Single token from final channel
}
```

#### 3. Reasoning Update (Analysis Channel)

```typescript
{
  type: 'reasoning';
  subtype: 'stream' | 'status';
  token?: string;          // For subtype: stream
  status?: string;         // For subtype: status
}
```

#### 4. Final Answer Update

```typescript
{
  type: 'finalAnswer';
  text: string;            // Complete response text
  interrupted: boolean;    // True if cut off by length limit
}
```

### ResponseNode

Full schema:

```typescript
interface ResponseNode {
  // Identity
  responseId: string;
  previousResponseId?: string;

  // User turn
  userInput: string;
  userFiles?: Array<{
    type: 'hash' | 'base64';
    name: string;
    value: string;
    mime: string;
  }>;
  userMessageId: string;

  // Assistant turn
  assistantAnalysis?: string;
  assistantFinal: string;
  assistantMessageId: string;

  // Metadata
  model: string;
  status: 'in_progress' | 'completed' | 'failed' | 'interrupted';
  created: Date;
  updated: Date;

  // Usage
  usage?: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };

  // Harmony-specific
  harmonyPrompt?: string;
  stopReason?: 'return' | 'end' | 'length' | 'stop';
  reasoningEffort?: 'low' | 'medium' | 'high';

  // Branching
  branchParentId?: string;
  branches?: string[];
}
```

---

## Error Handling

### Error Response Format

```typescript
{
  status: number;          // HTTP status code
  message: string;         // Human-readable error
  code?: string;           // Machine-readable code
  details?: any;           // Additional context
}
```

### HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET/PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Missing/invalid auth |
| 404 | Not Found | Resource doesn't exist |
| 413 | Payload Too Large | Message too long |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | llama.cpp down |

### Common Errors

#### 1. Invalid Input

```json
{
  "status": 400,
  "message": "Invalid input: 'input' must be between 1 and 10000 characters",
  "code": "INVALID_INPUT"
}
```

#### 2. Conversation Not Found

```json
{
  "status": 404,
  "message": "Conversation not found",
  "code": "NOT_FOUND"
}
```

#### 3. llama.cpp Unavailable

```json
{
  "status": 503,
  "message": "LLM service unavailable",
  "code": "SERVICE_UNAVAILABLE"
}
```

#### 4. Rate Limit

```json
{
  "status": 429,
  "message": "Rate limit exceeded. Please wait before sending another message.",
  "code": "RATE_LIMIT"
}
```

---

## Examples

### Complete Conversation Flow

#### 1. Create Conversation

```bash
CONV_ID=$(curl -s -X POST http://localhost:3000/conversations \
  -H "Content-Type: application/json" \
  -H "Cookie: session=xyz" \
  --data '{
    "model": "gpt-oss-120b",
    "title": "Test Conversation",
    "reasoningEffort": "medium"
  }' | jq -r '._id')

echo "Created conversation: $CONV_ID"
```

#### 2. Send First Message

```bash
curl -N http://localhost:3000/conversation/$CONV_ID/respond \
  -H "Content-Type: application/json" \
  -H "Cookie: session=xyz" \
  --data '{
    "input": "What is the capital of France?"
  }'
```

**Response** (streaming):
```
{"type":"status","status":"started"}
{"type":"reasoning","subtype":"stream","token":"This"}
{"type":"reasoning","subtype":"stream","token":" is"}
{"type":"reasoning","subtype":"stream","token":" asking"}
{"type":"reasoning","subtype":"stream","token":" about"}
{"type":"reasoning","subtype":"stream","token":" geography."}
{"type":"reasoning","subtype":"status","status":"Generating response..."}
{"type":"stream","token":"The"}
{"type":"stream","token":" capital"}
{"type":"stream","token":" of"}
{"type":"stream","token":" France"}
{"type":"stream","token":" is"}
{"type":"stream","token":" Paris"}
{"type":"stream","token":"."}
{"type":"finalAnswer","text":"The capital of France is Paris.","interrupted":false}
{"type":"status","status":"finished"}
```

#### 3. Get Conversation State

```bash
curl http://localhost:3000/conversation/$CONV_ID \
  -H "Cookie: session=xyz" | jq
```

**Response**:
```json
{
  "_id": "654abc123",
  "model": "gpt-oss-120b",
  "title": "Test Conversation",
  "responseNodes": [
    {
      "responseId": "resp_abc123",
      "userInput": "What is the capital of France?",
      "assistantAnalysis": "This is asking about geography.",
      "assistantFinal": "The capital of France is Paris.",
      "status": "completed"
    }
  ],
  "currentResponseId": "resp_abc123",
  "rootResponseId": "resp_abc123"
}
```

#### 4. Send Follow-up Message

```bash
curl -N http://localhost:3000/conversation/$CONV_ID/respond \
  -H "Content-Type: application/json" \
  -H "Cookie: session=xyz" \
  --data '{
    "input": "What about Germany?"
  }'
```

This automatically uses `previous_response_id` from `currentResponseId`.

#### 5. Create Branch

```bash
# Edit first message to create alternative path
curl -N http://localhost:3000/conversation/$CONV_ID/respond \
  -H "Content-Type: application/json" \
  -H "Cookie: session=xyz" \
  --data '{
    "input": "What is the capital of Spain?",
    "branch_from_response_id": "resp_abc123"
  }'
```

This creates a new response thread starting from the branch point.

---

## WebSocket Alternative (Future)

For lower latency, consider WebSocket protocol:

```javascript
const ws = new WebSocket('ws://localhost:3000/conversation/654abc123/stream');

ws.send(JSON.stringify({
  type: 'message',
  input: 'Hello!'
}));

ws.onmessage = (event) => {
  const update = JSON.parse(event.data);
  console.log(update);
};
```

This is **not implemented** in Phase 1 but is a potential optimization.

---

## Rate Limiting

**Limits**:
- **Messages**: 20 per minute per user/session
- **Conversations**: 10 created per hour per user/session

**Headers** (returned on rate limit):
```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000000
Retry-After: 60
```

---

## Versioning

API version is included in URL path for future compatibility:

```
Current: /conversation/{id}/respond
Future:  /v2/conversation/{id}/respond
```

Version 1 is implicit (no `/v1/` prefix).

---

## Next Steps

- See `01-IMPLEMENTATION-PLAN.md` for implementation details
- See `02-ARCHITECTURE.md` for system architecture
- See `00-RESEARCH-FINDINGS.md` for technical background
