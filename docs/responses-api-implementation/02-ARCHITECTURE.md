# System Architecture: Responses API Chat-UI

> **Last Updated**: 2025-11-20
> **Architecture**: Integrated Backend (Monolithic)

---

## Table of Contents

1. [Overview](#overview)
2. [System Diagram](#system-diagram)
3. [Data Model](#data-model)
4. [Backend Components](#backend-components)
5. [Frontend Components](#frontend-components)
6. [Data Flow](#data-flow)
7. [State Management](#state-management)

---

## Overview

### Architecture Principles

1. **Response-Centric**: Everything revolves around `ResponseNode` entities, not messages
2. **Harmony-Native**: Built specifically for harmony response format, not adapted from ChatML
3. **Integrated Backend**: All Responses API logic in SvelteKit (can extract later if needed)
4. **Thread-Based Branching**: Branches create new response threads (not tree structure)

### Key Differences from Original chat-ui

| Aspect | Original | This Fork |
|--------|----------|-----------|
| **Data Model** | Message tree with ancestors/children | Response chain with previous_response_id |
| **Format** | Generic/ChatML | Harmony response format only |
| **State Management** | Client-managed message history | Server-managed response chains |
| **Branching** | In-tree siblings | Separate response threads |
| **Reasoning** | Optional/model-specific | Built-in analysis channel |

---

## System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Browser (Frontend)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ ChatWindow   │  │ ResponseList │  │ BranchSelector       │  │
│  │ (Svelte)     │  │ (Svelte)     │  │ (Svelte)             │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│         │                  │                     │               │
│         └──────────────────┴─────────────────────┘               │
│                            │ HTTPS                               │
└────────────────────────────┼─────────────────────────────────────┘
                             │
┌────────────────────────────┼─────────────────────────────────────┐
│                  SvelteKit Backend                                │
│                            │                                      │
│  ┌─────────────────────────┼──────────────────────────┐          │
│  │      API Routes         │                          │          │
│  │  ┌──────────────────────▼────────────┐             │          │
│  │  │ /conversation/[id]/respond        │             │          │
│  │  │ POST: Create response             │             │          │
│  │  │ GET: Retrieve response            │             │          │
│  │  └──────────────┬────────────────────┘             │          │
│  └─────────────────┼──────────────────────────────────┘          │
│                    │                                              │
│  ┌─────────────────▼────────────────────────────────┐            │
│  │          ResponsesAPI Service                    │            │
│  │  ┌──────────────────────────────────────────┐   │            │
│  │  │ create() │ retrieve() │ update()         │   │            │
│  │  └──────────────────────────────────────────┘   │            │
│  └──────┬───────────────────────┬───────────────────┘            │
│         │                       │                                │
│  ┌──────▼──────┐        ┌───────▼────────┐                      │
│  │  Harmony    │        │   Response     │                      │
│  │  Builder/   │        │   Manager      │                      │
│  │  Parser     │        │                │                      │
│  └──────┬──────┘        └───────┬────────┘                      │
│         │                       │                                │
│  ┌──────▼────────────────┐      │                                │
│  │  llama.cpp Client     │      │                                │
│  │  (HTTP)               │      │                                │
│  └──────┬────────────────┘      │                                │
└─────────┼─────────────────────────┼─────────────────────────────┘
          │ HTTP                   │ MongoDB
          │                        │
┌─────────▼──────────────┐  ┌──────▼─────────────┐
│                        │  │                    │
│   llama.cpp Server     │  │   MongoDB          │
│   (gpt-oss-120b)       │  │   (State Storage)  │
│                        │  │                    │
│   - /completion        │  │   conversations    │
│   - /health            │  │   └─ responseNodes │
│                        │  │                    │
└────────────────────────┘  └────────────────────┘
```

---

## Data Model

### Core Entities

#### 1. ResponseNode

The atomic unit of the system - represents one turn of conversation.

```typescript
interface ResponseNode {
  // Identity
  responseId: string;          // resp_abc123 (unique)
  previousResponseId?: string; // Parent in chain

  // User turn
  userInput: string;           // User's message
  userFiles?: ResponseFile[];  // Attached files
  userMessageId: string;       // UUID for UI

  // Assistant turn (harmony format)
  assistantAnalysis?: string;  // <|channel|>analysis content
  assistantFinal: string;      // <|channel|>final content
  assistantMessageId: string;  // UUID for UI

  // Metadata
  model: string;               // 'gpt-oss-120b'
  status: 'in_progress' | 'completed' | 'failed' | 'interrupted';
  created: Date;
  updated: Date;

  // Statistics
  usage?: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };

  // Harmony-specific
  harmonyPrompt?: string;      // Full prompt sent
  stopReason?: 'return' | 'end' | 'length' | 'stop';
  reasoningEffort?: 'low' | 'medium' | 'high';

  // Branching
  branchParentId?: string;     // If branch, original parent
  branches?: string[];         // Alternative responses
}
```

**Example**:

```json
{
  "responseId": "resp_xyz789",
  "previousResponseId": "resp_abc123",
  "userInput": "What is 2+2?",
  "userMessageId": "msg_user_001",
  "assistantAnalysis": "This is a simple arithmetic question...",
  "assistantFinal": "The answer is 4.",
  "assistantMessageId": "msg_asst_001",
  "model": "gpt-oss-120b",
  "status": "completed",
  "created": "2025-11-20T10:00:00Z",
  "updated": "2025-11-20T10:00:02Z",
  "stopReason": "return",
  "reasoningEffort": "medium"
}
```

#### 2. Conversation

Container for response chains.

```typescript
interface Conversation {
  _id: ObjectId;

  // Ownership
  sessionId?: string;
  userId?: ObjectId;

  // Config
  model: string;              // 'gpt-oss-120b'
  title: string;

  // Response structure
  apiMode: 'responses';       // Always 'responses'
  responseNodes: ResponseNode[];
  currentResponseId?: string; // Active leaf
  rootResponseId?: string;    // First response

  // Settings
  systemMessage?: string;
  reasoningEffort: 'low' | 'medium' | 'high';

  // Metadata
  createdAt: Date;
  updatedAt: Date;
  userAgent?: string;
}
```

**Example**:

```json
{
  "_id": "654abc...",
  "sessionId": "session_xyz",
  "model": "gpt-oss-120b",
  "title": "Math Questions",
  "apiMode": "responses",
  "responseNodes": [
    { "responseId": "resp_1", ...},
    { "responseId": "resp_2", ...},
    { "responseId": "resp_3", ...}
  ],
  "currentResponseId": "resp_3",
  "rootResponseId": "resp_1",
  "systemMessage": "You are a helpful math tutor.",
  "reasoningEffort": "medium",
  "createdAt": "2025-11-20T09:00:00Z",
  "updatedAt": "2025-11-20T10:00:02Z"
}
```

### Response Chain Structure

#### Linear Chain (No Branching)

```
resp_1 (root)
  userInput: "Hello"
  assistantFinal: "Hi there!"
    │
    ├─ previousResponseId: null
    │
resp_2
  userInput: "What's 2+2?"
  assistantFinal: "It's 4."
    │
    ├─ previousResponseId: resp_1
    │
resp_3 (current)
  userInput: "Thanks!"
  assistantFinal: "You're welcome!"
    │
    └─ previousResponseId: resp_2
```

#### Branching Chain

When user edits earlier message or asks for alternative response:

```
resp_1 (root)
  userInput: "Tell me a story"
  assistantFinal: "Once upon a time..."
    │
    ├─ previousResponseId: null
    │
    ├──► resp_2a (branch A - main)
    │      userInput: "Make it about dragons"
    │      assistantFinal: "The dragon soared..."
    │        │
    │        └─ previousResponseId: resp_1
    │
    └──► resp_2b (branch B - alternative)
           userInput: "Make it about robots"
           assistantFinal: "The robot awakened..."
             │
             └─ previousResponseId: null (new thread!)
                branchParentId: resp_1
```

**Key difference**: Branch B doesn't use `previousResponseId: resp_1` because OpenAI's Responses API doesn't allow branching. Instead, it starts a **new thread** but tracks the logical branch point with `branchParentId`.

### MongoDB Schema

```javascript
db.conversations.createIndex({ userId: 1, updatedAt: -1 });
db.conversations.createIndex({ sessionId: 1, updatedAt: -1 });
db.conversations.createIndex({ 'responseNodes.responseId': 1 });
db.conversations.createIndex({ currentResponseId: 1 });
db.conversations.createIndex({ apiMode: 1 });
```

---

## Backend Components

### 1. Harmony Module

**Location**: `src/lib/server/harmony/`

#### HarmonyPromptBuilder

**Purpose**: Construct harmony-formatted prompts

```typescript
class HarmonyPromptBuilder {
  addSystem(content: string): this
  addDeveloper(content: string): this
  addUser(content: string): this
  addAssistant(content: string, channel: 'final' | 'analysis'): this
  build(): string

  static fromResponseNodes(
    nodes: ResponseNode[],
    systemMessage: string,
    reasoningEffort: string
  ): HarmonyPromptBuilder
}
```

**Usage**:

```typescript
const builder = HarmonyPromptBuilder.fromResponseNodes(
  conversationHistory,
  systemMessage,
  'medium'
);

builder.addUser('What is quantum physics?');

const prompt = builder.build();
// Returns full harmony-formatted prompt
```

#### HarmonyStreamParser

**Purpose**: Parse streaming responses from llama.cpp

```typescript
class HarmonyStreamParser {
  async *parse(
    stream: AsyncIterator<string>
  ): AsyncGenerator<HarmonyChunk>
}

type HarmonyChunk =
  | { type: 'reasoning', token: string }
  | { type: 'content', token: string }
  | { type: 'channelSwitch', from: 'analysis', to: 'final' }
  | { type: 'done', stopReason: string, analysis: string, final: string }
```

**Example flow**:

```
Input stream:
"<|channel|>analysis<|message|>Let me think... " →
  { type: 'reasoning', token: 'Let me think... ' }

"This is a physics question." →
  { type: 'reasoning', token: 'This is a physics question.' }

"<|channel|>final<|message|>Quantum physics is..." →
  { type: 'channelSwitch', from: 'analysis', to: 'final' }
  { type: 'content', token: 'Quantum physics is...' }

"<|return|>" →
  { type: 'done', stopReason: 'return', ... }
```

### 2. llama.cpp Client

**Location**: `src/lib/server/llamacpp/client.ts`

```typescript
class LlamaCppClient {
  constructor(baseUrl: string)

  async complete(params: CompletionParams): Promise<string>
  async *completeStream(params: CompletionParams): AsyncGenerator<string>
  async health(): Promise<boolean>
}
```

**Responsibilities**:
- HTTP communication with llama.cpp server
- SSE stream parsing
- Error handling and retries

### 3. Response Manager

**Location**: `src/lib/server/responses/manager.ts`

```typescript
class ResponseManager {
  async store(conversationId: ObjectId, node: ResponseNode): Promise<void>
  async get(conversationId: ObjectId, responseId: string): Promise<ResponseNode | null>
  async getChain(conversationId: ObjectId, responseId: string): Promise<ResponseNode[]>
  async getCurrentChain(conversationId: ObjectId): Promise<ResponseNode[]>
  async getBranches(conversationId: ObjectId, responseId: string): Promise<Map<string, string[]>>
  async updateStatus(conversationId: ObjectId, responseId: string, status: string): Promise<void>
}
```

**Responsibilities**:
- CRUD operations on ResponseNodes
- Chain traversal (walk backward via previousResponseId)
- Branch detection (find siblings)
- State updates

### 4. ResponsesAPI Service

**Location**: `src/lib/server/responses/index.ts`

```typescript
class ResponsesAPI {
  async create(
    params: ResponseCreateParams,
    conversation: Conversation
  ): Promise<AsyncGenerator<ResponseStreamEvent>>

  async retrieve(
    conversationId: ObjectId,
    responseId: string
  ): Promise<ResponseNode | null>
}
```

**Responsibilities**:
- Orchestrate response creation
- Coordinate HarmonyBuilder, LlamaCppClient, HarmonyParser, ResponseManager
- Stream management
- Error handling

**Flow** (`create()` method):

```
1. Get context chain (previousResponseId → root)
2. Build harmony prompt (HarmonyPromptBuilder)
3. Create initial ResponseNode (status: in_progress)
4. Store to DB
5. Call llama.cpp streaming
6. Parse harmony stream
7. Emit events to frontend
8. Update ResponseNode on completion
```

---

## Frontend Components

### 1. Page Component

**Location**: `src/routes/conversation/[id]/+page.svelte`

**Responsibilities**:
- Load conversation data
- Build response chain from currentResponseId
- Convert ResponseNodes → UI messages
- Handle user input
- Manage streaming updates

**Key Functions**:

```typescript
// Build chain from currentResponseId backward
function buildResponseChain(
  nodes: ResponseNode[],
  currentId: string
): ResponseNode[]

// Convert responses to message format for UI
function convertResponsesToMessages(
  chain: ResponseNode[]
): Message[]

// Find alternative responses at each level
function findBranches(
  nodes: ResponseNode[],
  chain: ResponseNode[]
): Map<string, string[]>

// Send message to backend
async function sendMessage(
  input: string,
  previousResponseId?: string
): Promise<void>

// Handle streaming response
async function handleStreamingResponse(
  response: Response
): Promise<void>
```

### 2. ChatWindow Component

**Location**: `src/lib/components/chat/ChatWindow.svelte`

**Props**:

```typescript
{
  messages: Message[],         // UI-friendly message array
  branches: Map<string, string[]>,  // Response alternatives
  onSendMessage: (input: string) => Promise<void>,
  onSwitchBranch: (responseId: string) => void,
  isStreaming: boolean
}
```

**Features**:
- Display messages in linear order
- Show reasoning in collapsible sections
- Branch selector UI
- Message input

### 3. ResponseMessage Component

**Location**: `src/lib/components/chat/ResponseMessage.svelte`

**Props**:

```typescript
{
  message: {
    id: string,
    from: 'user' | 'assistant',
    content: string,
    reasoning?: string,        // analysis channel
    responseId?: string,       // for assistants
    branches?: string[],       // alternative responses
  },
  onSwitchBranch?: (responseId: string) => void
}
```

**Features**:
- Show user message OR assistant response
- Collapsible reasoning section
- Branch switcher button (if branches exist)

---

## Data Flow

### 1. User Sends Message

```
┌─────────────┐
│   User      │ Types message, clicks send
│   Input     │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  ChatWindow.svelte                              │
│                                                 │
│  onSendMessage(input) {                         │
│    fetch('/conversation/123/respond', {         │
│      method: 'POST',                            │
│      body: JSON.stringify({                     │
│        input,                                   │
│        previous_response_id: currentResponseId  │
│      })                                         │
│    })                                           │
│  }                                              │
└──────┬──────────────────────────────────────────┘
       │ HTTP POST
       ▼
┌─────────────────────────────────────────────────┐
│  POST /conversation/[id]/respond                │
│                                                 │
│  1. Parse request                               │
│  2. Load conversation                           │
│  3. Call ResponsesAPI.create()                  │
│  4. Stream events back                          │
└──────┬──────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  ResponsesAPI.create()                          │
│                                                 │
│  1. Get context chain                           │
│  2. Build harmony prompt                        │
│  3. Create ResponseNode (in_progress)           │
│  4. Call llama.cpp                              │
│  5. Parse stream                                │
│  6. Emit events                                 │
│  7. Update ResponseNode (completed)             │
└──────┬──────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  llama.cpp Server                               │
│                                                 │
│  POST /completion                               │
│  {                                              │
│    "prompt": "<|start|>system...",              │
│    "stream": true,                              │
│    "stop": ["<|return|>", "<|end|>"]            │
│  }                                              │
│                                                 │
│  Returns: SSE stream of tokens                  │
└──────┬──────────────────────────────────────────┘
       │ SSE stream
       ▼
┌─────────────────────────────────────────────────┐
│  HarmonyStreamParser                            │
│                                                 │
│  Parses:                                        │
│  "data: {content: 'Let me think...'}"           │
│    → { type: 'reasoning', token: '...' }        │
│                                                 │
│  "data: {content: '<|channel|>final...'}"       │
│    → { type: 'channelSwitch' }                  │
│    → { type: 'content', token: '...' }          │
└──────┬──────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  Frontend (EventSource / fetch stream)          │
│                                                 │
│  Receives MessageUpdate events:                 │
│  - MessageUpdateType.Reasoning                  │
│  - MessageUpdateType.Stream                     │
│  - MessageUpdateType.FinalAnswer                │
│                                                 │
│  Updates UI incrementally                       │
└─────────────────────────────────────────────────┘
```

### 2. User Switches Branch

```
┌─────────────┐
│   User      │ Clicks alternative response button
│   Action    │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  ResponseMessage.svelte                         │
│                                                 │
│  onSwitchBranch(alternativeResponseId) {        │
│    // Update URL param                          │
│    goto(`/conversation/123?leaf=${altId}`)      │
│  }                                              │
└──────┬──────────────────────────────────────────┘
       │ Navigation
       ▼
┌─────────────────────────────────────────────────┐
│  +page.server.ts (Server Load)                  │
│                                                 │
│  1. Load conversation                           │
│  2. Get leafId from URL                         │
│  3. Build chain from leafId backward            │
│  4. Return to page                              │
└──────┬──────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  +page.svelte                                   │
│                                                 │
│  Renders new chain                              │
│  Shows different conversation path              │
└─────────────────────────────────────────────────┘
```

### 3. User Creates Branch

```
┌─────────────┐
│   User      │ Edits earlier message
│   Action    │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  ChatWindow.svelte                              │
│                                                 │
│  onEditMessage(messageId, newInput) {           │
│    fetch('/conversation/123/respond', {         │
│      method: 'POST',                            │
│      body: JSON.stringify({                     │
│        input: newInput,                         │
│        branch_from_response_id: messageId,      │
│        // NO previous_response_id!              │
│      })                                         │
│    })                                           │
│  }                                              │
└──────┬──────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│  ResponsesAPI.create()                          │
│                                                 │
│  Detects branching:                             │
│  - No previous_response_id                      │
│  - branch_from_response_id present              │
│                                                 │
│  Creates NEW response thread:                   │
│  - previousResponseId: null                     │
│  - branchParentId: branch_from_response_id      │
│                                                 │
│  Builds prompt with context from branch point   │
└─────────────────────────────────────────────────┘
```

---

## State Management

### Server State (MongoDB)

**Source of Truth**: MongoDB `conversations` collection

**What's stored**:
- All ResponseNodes (complete history)
- Current active path (currentResponseId)
- Conversation settings

**Characteristics**:
- Persistent
- Queryable
- Supports concurrent access

### Client State (Svelte)

**Derived from server**: Response chain built from currentResponseId

**What's stored**:
- Current message list (for display)
- Streaming state (in-progress response)
- UI state (expanded/collapsed reasoning)

**Characteristics**:
- Ephemeral (rebuilt on page load)
- Optimistic updates during streaming
- Synced on navigation

### State Synchronization

**On page load**:
```
Server → Client
1. Load conversation from DB
2. Build response chain
3. Convert to messages
4. Render UI
```

**During streaming**:
```
Server → Client (continuous)
1. Generate tokens
2. Emit MessageUpdate events
3. Client appends to display
4. Server saves completed ResponseNode
```

**On navigation**:
```
Client → Server → Client
1. User clicks branch
2. URL changes
3. Server rebuilds chain
4. Client re-renders
```

---

## Performance Considerations

### 1. Context Window Management

**Problem**: Long conversations exceed context window

**Solution**:
```typescript
// Truncate old responses when building prompt
function buildContextWithLimit(
  chain: ResponseNode[],
  maxTokens: number
): ResponseNode[] {
  // Keep recent N responses that fit in context
  // Always keep system message
}
```

### 2. Database Queries

**Optimization**: Index on `responseNodes.responseId` for fast lookups

```javascript
db.conversations.createIndex({ 'responseNodes.responseId': 1 });
```

**Alternative**: Store response chains in separate collection if conversations grow very large

### 3. Streaming Latency

**Factors**:
- llama.cpp generation speed
- Network latency (SvelteKit → Browser)
- Parsing overhead

**Optimizations**:
- Use chunked transfer encoding
- Minimize JSON serialization
- Batch small tokens before sending

---

## Security Considerations

### 1. Authentication

- Session-based or user-based conversation access
- Verify ownership before allowing reads/writes

### 2. Input Validation

- Sanitize user input
- Limit message length
- Validate file uploads

### 3. Rate Limiting

- Limit requests per user/session
- Prevent abuse of llama.cpp resources

---

## Scalability Path

### Current (Phase 1): Single Server

```
[Browser] → [SvelteKit + ResponsesAPI] → [llama.cpp] → [MongoDB]
```

**Supports**: 1-10 concurrent users

### Future (Phase 2): Extracted Service

```
[Browser] → [SvelteKit UI] → [Responses API Service] → [llama.cpp Pool] → [MongoDB]
                                        ↓
                                  [Redis Cache]
```

**Supports**: 10-100+ concurrent users

**Migration**: Copy `src/lib/server/responses/` to new service, add HTTP wrapper

---

## Next Steps

See `01-IMPLEMENTATION-PLAN.md` for detailed implementation steps and `03-API-SPECIFICATION.md` for API contracts.
