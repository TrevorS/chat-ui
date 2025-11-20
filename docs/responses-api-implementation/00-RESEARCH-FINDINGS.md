# Research Findings: Responses API Implementation

> **Date**: 2025-11-20
> **Purpose**: Upfront research for building a Responses API-first chat-ui fork using llama.cpp and gpt-oss-120b

---

## Table of Contents

1. [llama.cpp Server API](#llamacpp-server-api)
2. [gpt-oss-120b Model](#gpt-oss-120b-model)
3. [Harmony Response Format](#harmony-response-format)
4. [Implementation Considerations](#implementation-considerations)

---

## llama.cpp Server API

### Overview

llama.cpp provides a production-ready HTTP server with OpenAI-compatible endpoints for LLM inference.

### Key Endpoints

#### `/v1/chat/completions` (OpenAI-Compatible)
- **Purpose**: Chat completions with message history
- **Port**: Default 8080
- **Compatibility**: Fully compatible with OpenAI SDK
- **Streaming**: Supported via SSE (Server-Sent Events)

#### `/completion` (Native llama.cpp)
- **Purpose**: Direct text completion
- **Format**: Raw prompt completion
- **Use case**: Lower-level access for custom formatting

### Server Startup

```bash
# Basic startup
llama-server -m model.gguf --port 8080

# With GPU offloading
llama-server -m model.gguf --port 8080 -ngl 99

# With context size
llama-server -m model.gguf --port 8080 -c 4096
```

### `/completion` Endpoint Parameters

#### Core Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `prompt` | string | required | The input text prompt |
| `n_predict` | integer | 128 | Maximum tokens to generate |
| `temperature` | float | 0.8 | Randomness (0.0-2.0) |
| `top_k` | integer | 40 | Top-K sampling |
| `top_p` | float | 0.95 | Nucleus sampling |
| `stop` | array | [] | Stop sequences (excluded from output) |
| `stream` | boolean | false | Enable SSE streaming |

#### Example Request

```bash
curl http://localhost:8080/completion \
  -X POST \
  -H "Content-Type: application/json" \
  --data '{
    "prompt": "Your prompt here",
    "temperature": 0.7,
    "n_predict": 512,
    "stop": ["<|end|>", "\n\n"],
    "stream": true
  }'
```

#### Streaming Response Format

```
data: {"content": "Hello", "stop": false}
data: {"content": " world", "stop": false}
data: {"content": "!", "stop": true}
```

### `/v1/chat/completions` Endpoint

#### Request Format

```json
{
  "model": "gpt-oss-120b",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello!"}
  ],
  "temperature": 0.7,
  "max_tokens": 512,
  "stream": true
}
```

#### Streaming Response Format

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

---

## gpt-oss-120b Model

### Overview

- **Developer**: OpenAI
- **Type**: Open-weight language model
- **Parameters**: 117B total, 5.1B active (MoE architecture)
- **GPU Requirements**: Single 80GB GPU (H100, MI300X)
- **Training Format**: Harmony response format (REQUIRED)

### Critical Requirements

⚠️ **IMPORTANT**: gpt-oss-120b **MUST** be used with the harmony response format. It will **not work correctly** with standard ChatML or other formats.

### Model Files

#### HuggingFace Repositories

- **Full model**: `openai/gpt-oss-120b`
- **GGUF format**: `unsloth/gpt-oss-120b-GGUF` or `ggml-org/gpt-oss-120b-GGUF`

#### Recommended GGUF Quantization

For local deployment with llama.cpp:

- **Q4_K_M**: Good balance (32GB VRAM)
- **Q5_K_M**: Better quality (40GB VRAM)
- **Q6_K**: Near-full quality (48GB VRAM)
- **Q8_0**: Maximum quality (64GB VRAM)

### Download GGUF Model

```bash
# Using HuggingFace CLI
huggingface-cli download \
  ggml-org/gpt-oss-120b-GGUF \
  gpt-oss-120b-Q5_K_M.gguf \
  --local-dir ./models
```

### Knowledge Cutoff

- **Training data**: Up to June 2024
- **Current date**: Should be provided in system message

---

## Harmony Response Format

### Overview

The harmony response format is OpenAI's structured conversation format designed for:
- Clear channel separation (user-facing vs internal reasoning)
- Built-in tool calling support
- Chain-of-thought reasoning
- Compatibility with OSS ecosystems

### Core Architecture

#### Message Roles (Hierarchical Precedence)

1. **system** - Model identity, capabilities, constraints
2. **developer** - Instructions, function definitions
3. **user** - User inputs
4. **assistant** - Model responses
5. **tool** - Function/tool responses

#### Channel Types

| Channel | Purpose | Visibility |
|---------|---------|------------|
| `final` | User-facing responses | PUBLIC - Show to user |
| `analysis` | Internal reasoning/thinking | PRIVATE - Never show to user |
| `commentary` | Tool calls, preambles | INTERNAL - System use |

### Message Structure

```
<|start|>{header}<|message|>{content}<|end|>
```

#### Components

- `<|start|>`: Message beginning
- `{header}`: Role and routing information
- `<|message|>`: Separator between header and content
- `{content}`: Message body
- `<|end|>`: Message completion

### Special Tokens

| Token | ID | Purpose | Usage |
|-------|-----|---------|-------|
| `<|start|>` | 200006 | Begin message | Required at message start |
| `<|end|>` | 200007 | Complete message | Marks successful completion |
| `<|message|>` | 200008 | Header/content separator | Transitions to content |
| `<|channel|>` | 200005 | Channel designation | Routes to final/analysis/commentary |
| `<|constrain|>` | 200003 | Type constraint | Forces JSON/other formats |
| `<|return|>` | 200002 | Inference done | Signals model completion |
| `<|call|>` | 200012 | Function call | Triggers tool invocation |

### Example: Basic Conversation

```
<|start|>system<|message|>You are a helpful assistant.
Knowledge cutoff: June 2024
Current date: November 20, 2025
Reasoning: medium<|end|>

<|start|>user<|message|>What is the capital of France?<|end|>

<|start|>assistant<|channel|>analysis<|message|>This is a straightforward geography question. The user is asking about France's capital city, which is Paris.<|end|>

<|start|>assistant<|channel|>final<|message|>The capital of France is Paris.<|return|>
```

### Example: With Tool Calling

```
<|start|>developer<|message|>You have access to the following functions:

namespace functions {
  type get_weather = (_: {
    // The city name
    location: string,
    // Temperature unit
    unit?: "celsius" | "fahrenheit"
  }) => any;
}<|end|>

<|start|>user<|message|>What's the weather in Paris?<|end|>

<|start|>assistant to=functions.get_weather<|channel|>commentary<|constrain|> json
{"location": "Paris", "unit": "celsius"}<|call|>

<|start|>functions.get_weather to=assistant<|channel|>commentary<|message|>{"temperature": 18, "condition": "Partly cloudy"}<|end|>

<|start|>assistant<|channel|>final<|message|>The weather in Paris is currently 18°C and partly cloudy.<|return|>
```

### Key Rules

#### 1. Never Show Analysis to Users

```typescript
// When storing conversation history
function filterForHistory(messages: Message[]): Message[] {
  return messages.filter(msg => {
    // Only keep final channel messages for user display
    if (msg.role === 'assistant') {
      return msg.channel === 'final';
    }
    return true;
  });
}
```

#### 2. Replace `<|return|>` with `<|end|>`

```typescript
// When saving completed messages
function normalizeMessage(content: string): string {
  return content.replace(/<\|return\|>$/, '<|end|>');
}
```

#### 3. Specify Reasoning Effort

```
<|start|>system<|message|>...
Reasoning: high    // Extensive chain-of-thought
Reasoning: medium  // Balanced reasoning
Reasoning: low     // Minimal reasoning
<|end|>
```

#### 4. Use Official Renderer

Instead of manually building prompts, use the `openai-harmony` library:

```python
# Python
pip install openai-harmony

from openai_harmony import HarmonyRenderer

renderer = HarmonyRenderer()
prompt = renderer.render(messages)
```

```rust
// Rust
openai-harmony = "0.1"
```

### Built-in Tools

The harmony format supports two native tools:

#### Browser

```
<|start|>developer<|message|>namespace functions {
  type browser = (_: {
    // URL to visit or search query
    query: string
  }) => any;
}<|end|>
```

#### Python

```
<|start|>developer<|message|>namespace functions {
  type python = (_: {
    // Python code to execute
    code: string
  }) => any;
}<|end|>
```

---

## Implementation Considerations

### 1. Prompt Building Strategy

#### Option A: Use Official Renderer (Recommended)

```typescript
import { HarmonyRenderer } from 'openai-harmony';

const renderer = new HarmonyRenderer();

const messages = [
  { role: 'system', content: 'You are a helpful assistant.\nReasoning: medium' },
  { role: 'user', content: 'Hello!' }
];

const prompt = renderer.render(messages);
// Returns properly formatted harmony prompt
```

**Pros**:
- Guaranteed correct formatting
- Handles edge cases
- Official OpenAI support
- Automatic token management

**Cons**:
- Additional dependency
- May be Python/Rust only (need to verify TypeScript support)

#### Option B: Manual Implementation

```typescript
function buildHarmonyPrompt(messages: Message[]): string {
  let prompt = '';

  for (const msg of messages) {
    if (msg.role === 'system') {
      prompt += `<|start|>system<|message|>${msg.content}<|end|>\n`;
    } else if (msg.role === 'user') {
      prompt += `<|start|>user<|message|>${msg.content}<|end|>\n`;
    } else if (msg.role === 'assistant') {
      // For assistant, we need to handle channels
      if (msg.channel === 'analysis') {
        prompt += `<|start|>assistant<|channel|>analysis<|message|>${msg.content}<|end|>\n`;
      } else {
        // Default to final channel
        prompt += `<|start|>assistant<|channel|>final<|message|>${msg.content}<|return|>`;
      }
    }
  }

  // Start assistant response
  prompt += '<|start|>assistant<|channel|>analysis<|message|>';

  return prompt;
}
```

**Pros**:
- Full control
- No external dependencies
- Can optimize for specific use cases

**Cons**:
- Must handle all edge cases
- Easy to make mistakes
- Must stay updated with format changes

### 2. State Management

#### Response Storage Schema

```typescript
interface ResponseNode {
  // OpenAI Responses API fields
  responseId: string;          // resp_abc123
  previousResponseId?: string;

  // User input
  userInput: string;
  userMessageId: string;       // UUID for UI

  // Assistant output
  assistantAnalysis?: string;  // analysis channel content
  assistantFinal: string;      // final channel content
  assistantMessageId: string;  // UUID for UI

  // Metadata
  model: string;
  created: Date;
  status: 'in_progress' | 'completed' | 'failed';

  // Harmony-specific
  harmonyPrompt: string;       // Full prompt sent to llama.cpp
  stopReason: 'return' | 'end' | 'length' | 'stop';
}
```

### 3. Streaming Parsing

The model outputs in this order:
1. Analysis channel content (thinking)
2. Final channel content (user response)
3. Stop token (`<|return|>` or `<|end|>`)

```typescript
async function* parseHarmonyStream(
  stream: AsyncIterator<string>
): AsyncGenerator<HarmonyChunk> {
  let buffer = '';
  let currentChannel: 'analysis' | 'final' | null = null;
  let analysisContent = '';
  let finalContent = '';

  for await (const token of stream) {
    buffer += token;

    // Detect channel switch
    if (buffer.includes('<|channel|>analysis<|message|>')) {
      currentChannel = 'analysis';
      buffer = '';
      continue;
    }

    if (buffer.includes('<|channel|>final<|message|>')) {
      currentChannel = 'final';
      buffer = '';
      yield {
        type: 'channelSwitch',
        from: 'analysis',
        to: 'final',
      };
      continue;
    }

    // Check for stop tokens
    if (buffer.includes('<|return|>') || buffer.includes('<|end|>')) {
      yield {
        type: 'done',
        analysis: analysisContent,
        final: finalContent,
      };
      return;
    }

    // Emit content based on channel
    if (currentChannel === 'analysis') {
      analysisContent += token;
      yield {
        type: 'reasoning',
        token,
      };
    } else if (currentChannel === 'final') {
      finalContent += token;
      yield {
        type: 'content',
        token,
      };
    }
  }
}
```

### 4. llama.cpp Integration Points

#### Use `/completion` endpoint (Not `/v1/chat/completions`)

**Reason**: We need full control over the harmony format prompt. The chat completions endpoint applies its own formatting.

```typescript
async function callLlamaCpp(prompt: string): Promise<AsyncIterator<string>> {
  const response = await fetch('http://localhost:8080/completion', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      prompt,
      n_predict: 2048,
      temperature: 0.7,
      stop: ['<|return|>', '<|end|>', '<|call|>'],
      stream: true,
    }),
  });

  return parseSSE(response.body);
}
```

#### Stop Tokens

Critical stop sequences for gpt-oss-120b:
- `<|return|>` - Normal completion
- `<|end|>` - Message end
- `<|call|>` - Function call (if implementing tools)

### 5. Context Management

#### Building Context for Continuations

```typescript
function buildContextPrompt(
  responseNodes: ResponseNode[],
  systemMessage?: string
): string {
  let prompt = '';

  // System message
  if (systemMessage) {
    prompt += `<|start|>system<|message|>${systemMessage}<|end|>\n`;
  }

  // Previous turns (only final channel for history)
  for (const node of responseNodes) {
    prompt += `<|start|>user<|message|>${node.userInput}<|end|>\n`;
    // Only include final channel in history
    prompt += `<|start|>assistant<|channel|>final<|message|>${node.assistantFinal}<|end|>\n`;
  }

  return prompt;
}
```

### 6. Performance Considerations

#### Context Caching

llama.cpp supports KV cache reuse. To maximize performance:

```typescript
// Store hash of prompt prefix for cache reuse
interface CachedContext {
  promptHash: string;
  kvCacheId?: string;
  lastUsed: Date;
}

// When building prompts, reuse common prefixes
// e.g., system message + first N turns
```

#### Quantization Trade-offs

| Quantization | VRAM | Quality | Speed | Recommended |
|--------------|------|---------|-------|-------------|
| Q4_K_M | 32GB | Good | Fast | For testing |
| Q5_K_M | 40GB | Better | Medium | **Production** |
| Q6_K | 48GB | Excellent | Slower | High quality |
| Q8_0 | 64GB | Near-full | Slowest | Maximum quality |

### 7. Error Handling

#### Incomplete Responses

```typescript
// If stream ends without <|return|> or <|end|>
function handleIncompleteResponse(
  content: string,
  stopReason: string
): Response {
  return {
    status: 'completed',
    interrupted: stopReason === 'length',
    content: content.trim(),
    warning: stopReason === 'length'
      ? 'Response truncated due to length limit'
      : undefined,
  };
}
```

#### Malformed Harmony Format

```typescript
// Detect if model outputs invalid format
function validateHarmonyOutput(content: string): ValidationResult {
  const issues: string[] = [];

  // Check for required structure
  if (!content.includes('<|channel|>')) {
    issues.push('Missing channel designation');
  }

  if (!content.match(/<\|(return|end)\|>$/)) {
    issues.push('Missing proper termination');
  }

  // Check for unclosed tags
  const startCount = (content.match(/<\|start\|>/g) || []).length;
  const endCount = (content.match(/<\|end\|>/g) || []).length;

  if (startCount !== endCount) {
    issues.push('Mismatched start/end tags');
  }

  return {
    valid: issues.length === 0,
    issues,
  };
}
```

---

## Next Steps

1. **Implementation Plan** - Detailed step-by-step implementation (see `01-IMPLEMENTATION-PLAN.md`)
2. **Architecture Design** - System architecture and data models (see `02-ARCHITECTURE.md`)
3. **API Specification** - Endpoint definitions and contracts (see `03-API-SPECIFICATION.md`)

---

## References

- [llama.cpp Server Documentation](https://github.com/ggml-org/llama.cpp/blob/master/examples/server/README.md)
- [gpt-oss-120b Model Card](https://huggingface.co/openai/gpt-oss-120b)
- [OpenAI Harmony Format](https://cookbook.openai.com/articles/openai-harmony)
- [Harmony Response Format Guide](https://github.com/openai/harmony)
- [gpt-oss GitHub Repository](https://github.com/openai/gpt-oss)
