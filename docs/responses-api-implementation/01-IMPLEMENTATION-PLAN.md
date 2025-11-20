# Implementation Plan: Responses API Chat-UI

> **Project**: Fork chat-ui for Responses API-first architecture with llama.cpp + gpt-oss-120b
> **Timeline**: 6-8 weeks
> **Approach**: Integrated backend (Responses API logic in SvelteKit)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Phase 1: Foundation & Setup](#phase-1-foundation--setup)
3. [Phase 2: Harmony Format Implementation](#phase-2-harmony-format-implementation)
4. [Phase 3: Response Management](#phase-3-response-management)
5. [Phase 4: Frontend Adaptation](#phase-4-frontend-adaptation)
6. [Phase 5: Testing & Optimization](#phase-5-testing--optimization)
7. [Phase 6: Deployment & Documentation](#phase-6-deployment--documentation)

---

## Project Overview

### Goals

- Build a clean-slate Responses API implementation
- Use harmony response format natively (not adapted from Chat Completions)
- Integrate with llama.cpp serving gpt-oss-120b
- Support conversation branching via multiple response threads
- Maintain reasoning/analysis transparency

### Architecture Decision

**Integrated Backend**: All Responses API logic lives in the SvelteKit backend for:
- Simpler deployment (single service)
- Lower latency (no network hop)
- Faster development iteration
- Future extraction capability if needed

### Tech Stack

- **Frontend**: SvelteKit 2.x, Svelte 5.x, TypeScript
- **Backend**: SvelteKit API routes, Node.js
- **Database**: MongoDB 7.x
- **LLM Server**: llama.cpp (via HTTP)
- **Model**: gpt-oss-120b (GGUF format)
- **Format**: OpenAI Harmony Response Format

---

## Phase 1: Foundation & Setup

**Duration**: Week 1 (5-7 days)
**Complexity**: Medium

### 1.1 Fork and Clean Repository

#### Tasks

- [ ] Fork chat-ui repository to new repo (e.g., `chat-ui-responses`)
- [ ] Clean up unnecessary files and dependencies
- [ ] Remove Chat Completions-specific code
- [ ] Update README with new project description

#### Commands

```bash
# Clone the fork
git clone https://github.com/YOUR_USERNAME/chat-ui-responses.git
cd chat-ui-responses

# Create feature branch
git checkout -b initial-setup

# Remove old endpoint implementations (to be replaced)
rm -rf src/lib/server/endpoints/openai/*
# Keep the endpoints directory structure
```

#### Files to Update

**`package.json`**:
```json
{
  "name": "chat-ui-responses",
  "description": "Responses API-first chat UI for gpt-oss-120b",
  "version": "0.1.0"
}
```

**`README.md`**:
```markdown
# Chat-UI Responses

A Responses API-first chat interface powered by gpt-oss-120b and llama.cpp.

Features:
- Native OpenAI Responses API support
- Harmony response format implementation
- Chain-of-thought reasoning display
- Conversation branching
- Self-hosted with llama.cpp
```

### 1.2 Set Up llama.cpp

#### Tasks

- [ ] Download gpt-oss-120b GGUF model
- [ ] Set up llama.cpp server
- [ ] Test basic completion endpoint
- [ ] Configure for optimal performance

#### Steps

**Download Model**:

```bash
# Create models directory
mkdir -p models

# Download Q5_K_M quantization (recommended for production)
huggingface-cli download \
  ggml-org/gpt-oss-120b-GGUF \
  gpt-oss-120b-Q5_K_M.gguf \
  --local-dir ./models

# Or download Q4_K_M for testing (smaller, faster)
huggingface-cli download \
  ggml-org/gpt-oss-120b-GGUF \
  gpt-oss-120b-Q4_K_M.gguf \
  --local-dir ./models
```

**Start llama.cpp Server**:

```bash
# Clone llama.cpp
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp

# Build with CUDA (if you have NVIDIA GPU)
make LLAMA_CUDA=1

# Build with Metal (if you have Mac M1/M2/M3)
make LLAMA_METAL=1

# Build CPU-only
make

# Start server
./llama-server \
  -m ../models/gpt-oss-120b-Q5_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \
  -c 4096 \
  --log-disable

# Or with specific GPU layers
./llama-server \
  -m ../models/gpt-oss-120b-Q5_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 40 \
  -c 4096
```

**Test Endpoint**:

```bash
# Test basic completion
curl http://localhost:8080/completion \
  -X POST \
  -H "Content-Type: application/json" \
  --data '{
    "prompt": "Hello, my name is",
    "n_predict": 32,
    "temperature": 0.7
  }'
```

### 1.3 Database Schema Design

#### Tasks

- [ ] Design ResponseNode schema
- [ ] Design Conversation schema (response-centric)
- [ ] Create MongoDB indexes
- [ ] Write migration scripts

#### Schemas

**`src/lib/types/Response.ts`** (NEW):

```typescript
import type { ObjectId } from 'mongodb';

export interface ResponseNode {
  // OpenAI Responses API fields
  responseId: string;          // resp_abc123
  previousResponseId?: string; // Parent response

  // User input that generated this response
  userInput: string;
  userFiles?: ResponseFile[];
  userMessageId: string;       // UUID for UI display

  // Assistant output (harmony format specific)
  assistantAnalysis?: string;  // analysis channel content
  assistantFinal: string;      // final channel content
  assistantMessageId: string;  // UUID for UI display

  // Metadata
  model: string;
  status: 'in_progress' | 'completed' | 'failed' | 'interrupted';
  created: Date;
  updated: Date;

  // Usage stats
  usage?: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };

  // Harmony-specific metadata
  harmonyPrompt?: string;      // Full prompt sent to llama.cpp
  stopReason?: 'return' | 'end' | 'length' | 'stop';
  reasoningEffort?: 'low' | 'medium' | 'high';

  // Branching
  branchParentId?: string;     // If this is a branch, parent response
  branches?: string[];         // Child response IDs at this level
}

export interface ResponseFile {
  type: 'hash' | 'base64';
  name: string;
  value: string;
  mime: string;
}

export interface Conversation {
  _id: ObjectId;

  // User/session
  sessionId?: string;
  userId?: ObjectId;

  // Model and config
  model: string;
  title: string;

  // Response-centric structure
  apiMode: 'responses';        // Always 'responses' for this app
  responseNodes: ResponseNode[];
  currentResponseId?: string;  // Latest response in active path
  rootResponseId?: string;     // First response

  // Settings
  systemMessage?: string;
  reasoningEffort: 'low' | 'medium' | 'high';

  // Metadata
  createdAt: Date;
  updatedAt: Date;
  userAgent?: string;

  // Assistant
  assistantId?: ObjectId;
}
```

**MongoDB Indexes**:

```typescript
// src/lib/server/database.ts

await db.collection('conversations').createIndexes([
  { key: { userId: 1, updatedAt: -1 } },
  { key: { sessionId: 1, updatedAt: -1 } },
  { key: { 'responseNodes.responseId': 1 } },
  { key: { currentResponseId: 1 } },
]);
```

### 1.4 Environment Configuration

#### Tasks

- [ ] Add llama.cpp configuration
- [ ] Add Responses API settings
- [ ] Update config schema

#### Files

**`.env`**:

```bash
# MongoDB
MONGODB_URL=mongodb://localhost:27017/chat-responses

# llama.cpp
LLAMA_CPP_URL=http://localhost:8080
LLAMA_CPP_MODEL=gpt-oss-120b

# Responses API
RESPONSES_API_ENABLED=true
DEFAULT_REASONING_EFFORT=medium
DEFAULT_SYSTEM_MESSAGE="You are a helpful assistant.\nKnowledge cutoff: June 2024\nCurrent date: {{current_date}}\nReasoning: {{reasoning_effort}}"

# App
PUBLIC_APP_NAME=Chat-UI Responses
PUBLIC_ORIGIN=http://localhost:3000
```

**`src/lib/server/config.ts`**:

```typescript
import { z } from 'zod';

const configSchema = z.object({
  // Existing fields...
  MONGODB_URL: z.string().url(),

  // llama.cpp
  LLAMA_CPP_URL: z.string().url().default('http://localhost:8080'),
  LLAMA_CPP_MODEL: z.string().default('gpt-oss-120b'),

  // Responses API
  RESPONSES_API_ENABLED: z.boolean().default(true),
  DEFAULT_REASONING_EFFORT: z.enum(['low', 'medium', 'high']).default('medium'),
  DEFAULT_SYSTEM_MESSAGE: z.string(),

  // App
  PUBLIC_APP_NAME: z.string(),
  PUBLIC_ORIGIN: z.string().url(),
});

export const config = configSchema.parse(process.env);
```

### 1.5 Deliverables

- [ ] Clean forked repository
- [ ] llama.cpp server running with gpt-oss-120b
- [ ] Database schemas defined
- [ ] Environment configured
- [ ] Basic documentation updated

---

## Phase 2: Harmony Format Implementation

**Duration**: Week 2 (5-7 days)
**Complexity**: High

### 2.1 Harmony Prompt Builder

#### Tasks

- [ ] Implement harmony format message builder
- [ ] Handle all message roles
- [ ] Support channel routing
- [ ] Add validation

#### Implementation

**`src/lib/server/harmony/builder.ts`** (NEW):

```typescript
export interface HarmonyMessage {
  role: 'system' | 'developer' | 'user' | 'assistant' | 'tool';
  content: string;
  channel?: 'final' | 'analysis' | 'commentary';
  to?: string;  // For tool calls: "functions.function_name"
  from?: string;  // For tool responses
  constrain?: 'json';
}

export class HarmonyPromptBuilder {
  private messages: HarmonyMessage[] = [];

  addSystem(content: string): this {
    this.messages.push({ role: 'system', content });
    return this;
  }

  addDeveloper(content: string): this {
    this.messages.push({ role: 'developer', content });
    return this;
  }

  addUser(content: string): this {
    this.messages.push({ role: 'user', content });
    return this;
  }

  addAssistant(content: string, channel: 'final' | 'analysis' = 'final'): this {
    this.messages.push({ role: 'assistant', content, channel });
    return this;
  }

  addToolCall(toolName: string, args: string): this {
    this.messages.push({
      role: 'assistant',
      content: args,
      to: `functions.${toolName}`,
      channel: 'commentary',
      constrain: 'json',
    });
    return this;
  }

  addToolResponse(toolName: string, result: string): this {
    this.messages.push({
      role: 'tool',
      content: result,
      from: `functions.${toolName}`,
      channel: 'commentary',
    });
    return this;
  }

  build(): string {
    let prompt = '';

    for (const msg of this.messages) {
      prompt += this.formatMessage(msg);
    }

    // Start assistant response (analysis first, then final)
    prompt += '<|start|>assistant<|channel|>analysis<|message|>';

    return prompt;
  }

  private formatMessage(msg: HarmonyMessage): string {
    let formatted = '<|start|>';

    // Role
    formatted += msg.role;

    // Routing (to/from for tool calls)
    if (msg.to) {
      formatted += ` to=${msg.to}`;
    }
    if (msg.from) {
      formatted += ` ${msg.from} to=assistant`;
    }

    // Channel designation (if not user/system/developer)
    if (msg.channel && msg.role !== 'user') {
      formatted += `<|channel|>${msg.channel}`;
    }

    // Content
    formatted += '<|message|>';

    // Constraint (for JSON output)
    if (msg.constrain) {
      formatted += `<|constrain|> ${msg.constrain}\n`;
    }

    formatted += msg.content;

    // End token (or special token for tool calls)
    if (msg.to) {
      formatted += '<|call|>\n';
    } else if (msg.role === 'assistant' && msg.channel === 'final') {
      formatted += '<|return|>';
    } else {
      formatted += '<|end|>\n';
    }

    return formatted;
  }

  // Helper to build from conversation history
  static fromResponseNodes(
    nodes: ResponseNode[],
    systemMessage: string,
    reasoningEffort: string = 'medium'
  ): HarmonyPromptBuilder {
    const builder = new HarmonyPromptBuilder();

    // System message with metadata
    const currentDate = new Date().toLocaleDateString('en-US', {
      year: 'numeric',
      month: 'long',
      day: 'numeric',
    });

    builder.addSystem(
      systemMessage
        .replace('{{current_date}}', currentDate)
        .replace('{{reasoning_effort}}', reasoningEffort)
    );

    // Add conversation history (only final channel)
    for (const node of nodes) {
      builder.addUser(node.userInput);
      builder.addAssistant(node.assistantFinal, 'final');
    }

    return builder;
  }
}
```

**Tests** (`src/lib/server/harmony/builder.test.ts`):

```typescript
import { describe, it, expect } from 'vitest';
import { HarmonyPromptBuilder } from './builder';

describe('HarmonyPromptBuilder', () => {
  it('builds basic conversation', () => {
    const prompt = new HarmonyPromptBuilder()
      .addSystem('You are a helpful assistant.')
      .addUser('Hello!')
      .build();

    expect(prompt).toContain('<|start|>system<|message|>You are a helpful assistant.<|end|>');
    expect(prompt).toContain('<|start|>user<|message|>Hello!<|end|>');
    expect(prompt).toContain('<|start|>assistant<|channel|>analysis<|message|>');
  });

  it('handles tool calls', () => {
    const prompt = new HarmonyPromptBuilder()
      .addToolCall('get_weather', '{"location": "Paris"}')
      .build();

    expect(prompt).toContain('to=functions.get_weather');
    expect(prompt).toContain('<|constrain|> json');
    expect(prompt).toContain('<|call|>');
  });

  it('builds from response nodes', () => {
    const nodes = [
      {
        userInput: 'What is 2+2?',
        assistantFinal: 'The answer is 4.',
      },
    ];

    const prompt = HarmonyPromptBuilder.fromResponseNodes(
      nodes as any,
      'You are a helpful assistant.\nReasoning: medium',
      'medium'
    );

    const built = prompt.build();
    expect(built).toContain('You are a helpful assistant');
    expect(built).toContain('What is 2+2?');
    expect(built).toContain('The answer is 4.');
  });
});
```

### 2.2 Harmony Stream Parser

#### Tasks

- [ ] Parse SSE stream from llama.cpp
- [ ] Detect channel switches
- [ ] Extract analysis vs final content
- [ ] Handle stop tokens

#### Implementation

**`src/lib/server/harmony/parser.ts`** (NEW):

```typescript
export type HarmonyChunkType =
  | 'reasoning'      // analysis channel
  | 'content'        // final channel
  | 'channelSwitch'  // switching between channels
  | 'done';          // completion

export interface HarmonyChunk {
  type: HarmonyChunkType;
  token?: string;
  from?: 'analysis' | 'final';
  to?: 'analysis' | 'final';
  stopReason?: 'return' | 'end' | 'length';
  analysis?: string;  // Full analysis content
  final?: string;     // Full final content
}

export class HarmonyStreamParser {
  private buffer = '';
  private currentChannel: 'analysis' | 'final' | null = null;
  private analysisContent = '';
  private finalContent = '';
  private inMessage = false;

  async *parse(stream: AsyncIterator<string>): AsyncGenerator<HarmonyChunk> {
    for await (const token of stream) {
      yield* this.processToken(token);
    }

    // Handle incomplete streams
    if (this.buffer || this.finalContent || this.analysisContent) {
      yield {
        type: 'done',
        stopReason: 'length',
        analysis: this.analysisContent,
        final: this.finalContent,
      };
    }
  }

  private *processToken(token: string): Generator<HarmonyChunk> {
    this.buffer += token;

    // Check for channel designation
    if (this.buffer.includes('<|channel|>analysis<|message|>')) {
      this.currentChannel = 'analysis';
      this.inMessage = true;
      this.buffer = this.buffer.split('<|channel|>analysis<|message|>')[1] || '';
      return;
    }

    if (this.buffer.includes('<|channel|>final<|message|>')) {
      const wasAnalysis = this.currentChannel === 'analysis';
      this.currentChannel = 'final';
      this.inMessage = true;
      this.buffer = this.buffer.split('<|channel|>final<|message|>')[1] || '';

      if (wasAnalysis) {
        yield {
          type: 'channelSwitch',
          from: 'analysis',
          to: 'final',
        };
      }
      return;
    }

    // Check for stop tokens
    if (this.buffer.includes('<|return|>')) {
      yield {
        type: 'done',
        stopReason: 'return',
        analysis: this.analysisContent,
        final: this.finalContent,
      };
      return;
    }

    if (this.buffer.includes('<|end|>')) {
      yield {
        type: 'done',
        stopReason: 'end',
        analysis: this.analysisContent,
        final: this.finalContent,
      };
      return;
    }

    // If we're in a message, emit the token
    if (this.inMessage && this.currentChannel) {
      // Don't emit if buffer contains special tokens being processed
      if (this.buffer.includes('<|')) {
        // Wait for complete token
        return;
      }

      const cleanToken = this.buffer;
      this.buffer = '';

      if (this.currentChannel === 'analysis') {
        this.analysisContent += cleanToken;
        yield {
          type: 'reasoning',
          token: cleanToken,
        };
      } else if (this.currentChannel === 'final') {
        this.finalContent += cleanToken;
        yield {
          type: 'content',
          token: cleanToken,
        };
      }
    }
  }
}
```

### 2.3 llama.cpp Client

#### Tasks

- [ ] Create HTTP client for llama.cpp
- [ ] Support streaming and non-streaming
- [ ] Handle SSE parsing
- [ ] Add error handling

#### Implementation

**`src/lib/server/llamacpp/client.ts`** (NEW):

```typescript
import { config } from '../config';

export interface CompletionParams {
  prompt: string;
  temperature?: number;
  n_predict?: number;
  top_k?: number;
  top_p?: number;
  stop?: string[];
  stream?: boolean;
}

export class LlamaCppClient {
  private baseUrl: string;

  constructor(baseUrl = config.LLAMA_CPP_URL) {
    this.baseUrl = baseUrl.replace(/\/$/, '');
  }

  async complete(params: CompletionParams): Promise<string> {
    const response = await fetch(`${this.baseUrl}/completion`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        prompt: params.prompt,
        temperature: params.temperature ?? 0.7,
        n_predict: params.n_predict ?? 2048,
        top_k: params.top_k ?? 40,
        top_p: params.top_p ?? 0.95,
        stop: params.stop ?? ['<|return|>', '<|end|>'],
        stream: false,
      }),
    });

    if (!response.ok) {
      throw new Error(`llama.cpp error: ${response.statusText}`);
    }

    const data = await response.json();
    return data.content;
  }

  async *completeStream(params: CompletionParams): AsyncGenerator<string> {
    const response = await fetch(`${this.baseUrl}/completion`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        prompt: params.prompt,
        temperature: params.temperature ?? 0.7,
        n_predict: params.n_predict ?? 2048,
        top_k: params.top_k ?? 40,
        top_p: params.top_p ?? 0.95,
        stop: params.stop ?? ['<|return|>', '<|end|>'],
        stream: true,
      }),
    });

    if (!response.ok) {
      throw new Error(`llama.cpp error: ${response.statusText}`);
    }

    if (!response.body) {
      throw new Error('No response body');
    }

    yield* this.parseSSE(response.body);
  }

  private async *parseSSE(body: ReadableStream<Uint8Array>): AsyncGenerator<string> {
    const reader = body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    try {
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');

        // Keep last incomplete line in buffer
        buffer = lines.pop() || '';

        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = JSON.parse(line.slice(6));

            if (data.content) {
              yield data.content;
            }

            if (data.stop) {
              return;
            }
          }
        }
      }
    } finally {
      reader.releaseLock();
    }
  }

  async health(): Promise<boolean> {
    try {
      const response = await fetch(`${this.baseUrl}/health`, {
        method: 'GET',
      });
      return response.ok;
    } catch {
      return false;
    }
  }
}
```

### 2.4 Deliverables

- [ ] Harmony prompt builder with tests
- [ ] Harmony stream parser with tests
- [ ] llama.cpp client with tests
- [ ] Integration tests for end-to-end flow

---

## Phase 3: Response Management

**Duration**: Week 3 (5-7 days)
**Complexity**: High

### 3.1 Response Manager

#### Tasks

- [ ] Create ResponseManager class
- [ ] Implement state storage
- [ ] Build context retrieval
- [ ] Handle branching

#### Implementation

**`src/lib/server/responses/manager.ts`** (NEW):

```typescript
import { collections } from '../database';
import type { ResponseNode, Conversation } from '$lib/types/Response';
import type { ObjectId } from 'mongodb';

export class ResponseManager {
  /**
   * Store a new response node
   */
  async store(
    conversationId: ObjectId,
    responseNode: ResponseNode
  ): Promise<void> {
    await collections.conversations.updateOne(
      { _id: conversationId },
      {
        $push: { responseNodes: responseNode },
        $set: {
          currentResponseId: responseNode.responseId,
          updatedAt: new Date(),
        },
      }
    );
  }

  /**
   * Get a specific response by ID
   */
  async get(
    conversationId: ObjectId,
    responseId: string
  ): Promise<ResponseNode | null> {
    const conv = await collections.conversations.findOne({ _id: conversationId });
    if (!conv) return null;

    return conv.responseNodes.find(n => n.responseId === responseId) || null;
  }

  /**
   * Build response chain from responseId back to root
   */
  async getChain(
    conversationId: ObjectId,
    responseId: string
  ): Promise<ResponseNode[]> {
    const conv = await collections.conversations.findOne({ _id: conversationId });
    if (!conv) return [];

    const chain: ResponseNode[] = [];
    let current = conv.responseNodes.find(n => n.responseId === responseId);

    while (current) {
      chain.unshift(current);

      if (!current.previousResponseId) break;

      current = conv.responseNodes.find(
        n => n.responseId === current!.previousResponseId
      );
    }

    return chain;
  }

  /**
   * Get the current active chain
   */
  async getCurrentChain(conversationId: ObjectId): Promise<ResponseNode[]> {
    const conv = await collections.conversations.findOne({ _id: conversationId });
    if (!conv || !conv.currentResponseId) return [];

    return this.getChain(conversationId, conv.currentResponseId);
  }

  /**
   * Find alternative responses (branches) at each level
   */
  async getBranches(
    conversationId: ObjectId,
    responseId: string
  ): Promise<Map<string, string[]>> {
    const conv = await collections.conversations.findOne({ _id: conversationId });
    if (!conv) return new Map();

    const chain = await this.getChain(conversationId, responseId);
    const branches = new Map<string, string[]>();

    for (const node of chain) {
      // Find siblings (same previousResponseId)
      const siblings = conv.responseNodes
        .filter(n =>
          n.previousResponseId === node.previousResponseId &&
          n.responseId !== node.responseId
        )
        .map(n => n.responseId);

      if (siblings.length > 0) {
        branches.set(node.responseId, siblings);
      }
    }

    return branches;
  }

  /**
   * Update response status
   */
  async updateStatus(
    conversationId: ObjectId,
    responseId: string,
    status: ResponseNode['status'],
    updates?: Partial<ResponseNode>
  ): Promise<void> {
    await collections.conversations.updateOne(
      { _id: conversationId, 'responseNodes.responseId': responseId },
      {
        $set: {
          'responseNodes.$.status': status,
          'responseNodes.$.updated': new Date(),
          ...Object.fromEntries(
            Object.entries(updates || {}).map(([k, v]) => [`responseNodes.$.${k}`, v])
          ),
        },
      }
    );
  }
}
```

### 3.2 Responses API Service

#### Tasks

- [ ] Create main ResponsesAPI class
- [ ] Implement `create()` method
- [ ] Implement `retrieve()` method
- [ ] Handle streaming

#### Implementation

**`src/lib/server/responses/index.ts`** (NEW):

```typescript
import { LlamaCppClient } from '../llamacpp/client';
import { ResponseManager } from './manager';
import { HarmonyPromptBuilder } from '../harmony/builder';
import { HarmonyStreamParser } from '../harmony/parser';
import type { ResponseNode, Conversation } from '$lib/types/Response';
import type { ObjectId } from 'mongodb';
import { nanoid } from 'nanoid';
import { config } from '../config';

export interface ResponseCreateParams {
  conversationId: ObjectId;
  input: string;
  files?: ResponseNode['userFiles'];
  previous_response_id?: string;
  stream?: boolean;
  temperature?: number;
}

export interface ResponseStreamEvent {
  type: 'metadata' | 'reasoning' | 'content' | 'channelSwitch' | 'done' | 'error';
  responseId?: string;
  token?: string;
  from?: string;
  to?: string;
  analysis?: string;
  final?: string;
  error?: string;
}

export class ResponsesAPI {
  private llama: LlamaCppClient;
  private manager: ResponseManager;

  constructor() {
    this.llama = new LlamaCppClient();
    this.manager = new ResponseManager();
  }

  /**
   * Create a new response
   */
  async create(
    params: ResponseCreateParams,
    conversation: Conversation
  ): Promise<AsyncGenerator<ResponseStreamEvent>> {
    const responseId = `resp_${nanoid(24)}`;

    // Get context
    const contextChain = params.previous_response_id
      ? await this.manager.getChain(params.conversationId, params.previous_response_id)
      : [];

    // Build harmony prompt
    const promptBuilder = HarmonyPromptBuilder.fromResponseNodes(
      contextChain,
      conversation.systemMessage || config.DEFAULT_SYSTEM_MESSAGE,
      conversation.reasoningEffort
    );

    // Add current user input
    promptBuilder.addUser(params.input);

    const prompt = promptBuilder.build();

    // Create initial response node
    const responseNode: ResponseNode = {
      responseId,
      previousResponseId: params.previous_response_id,
      userInput: params.input,
      userFiles: params.files,
      userMessageId: nanoid(),
      assistantFinal: '',
      assistantAnalysis: '',
      assistantMessageId: nanoid(),
      model: config.LLAMA_CPP_MODEL,
      status: 'in_progress',
      created: new Date(),
      updated: new Date(),
      harmonyPrompt: prompt,
      reasoningEffort: conversation.reasoningEffort,
    };

    // Store initial node
    await this.manager.store(params.conversationId, responseNode);

    // Stream generation
    return this.streamResponse(params.conversationId, responseId, prompt, params);
  }

  private async *streamResponse(
    conversationId: ObjectId,
    responseId: string,
    prompt: string,
    params: ResponseCreateParams
  ): AsyncGenerator<ResponseStreamEvent> {
    // Emit metadata
    yield {
      type: 'metadata',
      responseId,
    };

    try {
      // Get llama.cpp stream
      const rawStream = this.llama.completeStream({
        prompt,
        temperature: params.temperature,
        stop: ['<|return|>', '<|end|>'],
      });

      // Parse harmony format
      const parser = new HarmonyStreamParser();
      const harmonyStream = parser.parse(rawStream);

      let analysis = '';
      let final = '';

      for await (const chunk of harmonyStream) {
        if (chunk.type === 'reasoning' && chunk.token) {
          analysis += chunk.token;
          yield {
            type: 'reasoning',
            token: chunk.token,
          };
        } else if (chunk.type === 'content' && chunk.token) {
          final += chunk.token;
          yield {
            type: 'content',
            token: chunk.token,
          };
        } else if (chunk.type === 'channelSwitch') {
          yield {
            type: 'channelSwitch',
            from: chunk.from,
            to: chunk.to,
          };
        } else if (chunk.type === 'done') {
          // Update response node
          await this.manager.updateStatus(conversationId, responseId, 'completed', {
            assistantAnalysis: analysis || chunk.analysis,
            assistantFinal: final || chunk.final,
            stopReason: chunk.stopReason,
          });

          yield {
            type: 'done',
            analysis: analysis || chunk.analysis,
            final: final || chunk.final,
          };
          return;
        }
      }
    } catch (error) {
      // Update status to failed
      await this.manager.updateStatus(conversationId, responseId, 'failed');

      yield {
        type: 'error',
        error: error instanceof Error ? error.message : 'Unknown error',
      };
    }
  }

  /**
   * Retrieve a response
   */
  async retrieve(
    conversationId: ObjectId,
    responseId: string
  ): Promise<ResponseNode | null> {
    return this.manager.get(conversationId, responseId);
  }
}
```

### 3.3 Deliverables

- [ ] ResponseManager with full CRUD operations
- [ ] ResponsesAPI service
- [ ] Unit tests for manager
- [ ] Integration tests for API

---

## Phase 4: Frontend Adaptation

**Duration**: Weeks 4-5 (10-14 days)
**Complexity**: High

### 4.1 API Route

#### Tasks

- [ ] Create POST `/conversation/[id]/respond` endpoint
- [ ] Handle streaming responses
- [ ] Emit MessageUpdate events

#### Implementation

**`src/routes/conversation/[id]/respond/+server.ts`** (NEW):

```typescript
import { error, json } from '@sveltejs/kit';
import { z } from 'zod';
import { collections } from '$lib/server/database';
import { ObjectId } from 'mongodb';
import { ResponsesAPI } from '$lib/server/responses';
import {
  MessageUpdateType,
  MessageReasoningUpdateType,
  MessageUpdateStatus,
  type MessageUpdate,
} from '$lib/types/MessageUpdate';

const requestSchema = z.object({
  input: z.string().min(1),
  files: z.array(z.object({
    type: z.enum(['hash', 'base64']),
    name: z.string(),
    value: z.string(),
    mime: z.string(),
  })).optional(),
  previous_response_id: z.string().optional(),
  temperature: z.number().min(0).max(2).optional(),
});

export async function POST({ params, request, locals }) {
  const conversationId = new ObjectId(params.id);

  // Auth check
  const userId = locals.user?._id ?? locals.sessionId;
  if (!userId) {
    error(401, 'Unauthorized');
  }

  // Get conversation
  const conv = await collections.conversations.findOne({
    _id: conversationId,
    $or: [{ userId }, { sessionId: locals.sessionId }],
  });

  if (!conv) {
    error(404, 'Conversation not found');
  }

  // Parse request
  const body = requestSchema.parse(await request.json());

  // Create ResponsesAPI instance
  const responsesAPI = new ResponsesAPI();

  // Create stream
  const responseStream = await responsesAPI.create(
    {
      conversationId,
      input: body.input,
      files: body.files,
      previous_response_id: body.previous_response_id || conv.currentResponseId,
      stream: true,
      temperature: body.temperature,
    },
    conv
  );

  // Convert to MessageUpdate format for frontend
  const stream = new ReadableStream({
    async start(controller) {
      try {
        // Emit started
        const startUpdate: MessageUpdate = {
          type: MessageUpdateType.Status,
          status: MessageUpdateStatus.Started,
        };
        controller.enqueue(JSON.stringify(startUpdate) + '\n');

        for await (const event of responseStream) {
          let update: MessageUpdate | null = null;

          switch (event.type) {
            case 'reasoning':
              update = {
                type: MessageUpdateType.Reasoning,
                subtype: MessageReasoningUpdateType.Stream,
                token: event.token!,
              };
              break;

            case 'content':
              update = {
                type: MessageUpdateType.Stream,
                token: event.token!,
              };
              break;

            case 'channelSwitch':
              update = {
                type: MessageUpdateType.Reasoning,
                subtype: MessageReasoningUpdateType.Status,
                status: 'Generating response...',
              };
              break;

            case 'done':
              update = {
                type: MessageUpdateType.FinalAnswer,
                text: event.final || '',
                interrupted: false,
              };
              break;

            case 'error':
              update = {
                type: MessageUpdateType.Status,
                status: MessageUpdateStatus.Error,
                message: event.error,
              };
              break;
          }

          if (update) {
            controller.enqueue(JSON.stringify(update) + '\n');
          }
        }

        // Emit finished
        const finishedUpdate: MessageUpdate = {
          type: MessageUpdateType.Status,
          status: MessageUpdateStatus.Finished,
        };
        controller.enqueue(JSON.stringify(finishedUpdate) + '\n');

      } catch (err) {
        const errorUpdate: MessageUpdate = {
          type: MessageUpdateType.Status,
          status: MessageUpdateStatus.Error,
          message: err instanceof Error ? err.message : 'Unknown error',
        };
        controller.enqueue(JSON.stringify(errorUpdate) + '\n');
      } finally {
        controller.close();
      }
    },
  });

  return new Response(stream, {
    headers: {
      'Content-Type': 'application/x-ndjson',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}

export async function GET({ params, locals }) {
  const conversationId = new ObjectId(params.id);
  const responseId = params.responseId;

  const userId = locals.user?._id ?? locals.sessionId;
  if (!userId) {
    error(401, 'Unauthorized');
  }

  const conv = await collections.conversations.findOne({
    _id: conversationId,
    $or: [{ userId }, { sessionId: locals.sessionId }],
  });

  if (!conv) {
    error(404, 'Conversation not found');
  }

  const responsesAPI = new ResponsesAPI();
  const response = await responsesAPI.retrieve(conversationId, responseId);

  if (!response) {
    error(404, 'Response not found');
  }

  return json(response);
}
```

### 4.2 Frontend Page Component

See full implementation in `02-ARCHITECTURE.md` section on Frontend.

### 4.3 Deliverables

- [ ] `/respond` API endpoint
- [ ] Page component updated
- [ ] Message display components
- [ ] Branch navigation UI

---

## Phase 5: Testing & Optimization

**Duration**: Week 6 (5-7 days)
**Complexity**: Medium

### 5.1 Testing Strategy

- [ ] Unit tests for all utilities
- [ ] Integration tests for API endpoints
- [ ] End-to-end tests with Playwright
- [ ] Load testing llama.cpp integration

### 5.2 Optimization

- [ ] Prompt caching investigation
- [ ] Response node indexing
- [ ] Frontend bundle optimization
- [ ] Memory leak checks

---

## Phase 6: Deployment & Documentation

**Duration**: Week 7-8 (10-14 days)
**Complexity**: Low-Medium

### 6.1 Docker Setup

**`docker-compose.yml`**:

```yaml
version: '3.8'

services:
  chat-ui:
    build: .
    ports:
      - "3000:3000"
    environment:
      - MONGODB_URL=mongodb://mongo:27017/chat-responses
      - LLAMA_CPP_URL=http://llama-cpp:8080
      - LLAMA_CPP_MODEL=gpt-oss-120b
    depends_on:
      - mongo
      - llama-cpp

  llama-cpp:
    image: ghcr.io/ggerganov/llama.cpp:server
    ports:
      - "8080:8080"
    volumes:
      - ./models:/models
    command: >
      -m /models/gpt-oss-120b-Q5_K_M.gguf
      --host 0.0.0.0
      --port 8080
      -ngl 99
      -c 4096
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  mongo:
    image: mongo:7
    volumes:
      - mongo-data:/data/db
    ports:
      - "27017:27017"

volumes:
  mongo-data:
```

### 6.2 Documentation

- [ ] User guide
- [ ] Deployment guide
- [ ] API documentation
- [ ] Architecture diagrams

---

## Success Criteria

- [ ] Full conversation with gpt-oss-120b works end-to-end
- [ ] Reasoning/analysis properly displayed
- [ ] Branching creates new response threads
- [ ] Streaming is smooth and responsive
- [ ] All tests passing
- [ ] Docker deployment works
- [ ] Documentation complete

---

## Timeline Summary

| Phase | Duration | Cumulative |
|-------|----------|------------|
| 1. Foundation | 5-7 days | Week 1 |
| 2. Harmony Format | 5-7 days | Week 2 |
| 3. Response Management | 5-7 days | Week 3 |
| 4. Frontend | 10-14 days | Weeks 4-5 |
| 5. Testing | 5-7 days | Week 6 |
| 6. Deployment & Docs | 10-14 days | Weeks 7-8 |
| **Total** | **40-56 days** | **6-8 weeks** |

---

## Next Steps

1. Review this plan
2. Set up development environment
3. Start Phase 1: Foundation & Setup
4. Proceed phase by phase

See also:
- `00-RESEARCH-FINDINGS.md` - Research background
- `02-ARCHITECTURE.md` - System architecture
- `03-API-SPECIFICATION.md` - API contracts
