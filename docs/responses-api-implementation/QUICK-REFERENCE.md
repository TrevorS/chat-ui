# Quick Reference Card

> **Ultra-condensed reference for implementation**

---

## Key Components

### Harmony Format Structure
```
<|start|>system<|message|>SYSTEM_MESSAGE<|end|>
<|start|>user<|message|>USER_INPUT<|end|>
<|start|>assistant<|channel|>analysis<|message|>REASONING<|end|>
<|start|>assistant<|channel|>final<|message|>RESPONSE<|return|>
```

### Special Tokens
| Token | ID | Purpose |
|-------|-----|---------|
| `<|start|>` | 200006 | Begin message |
| `<|end|>` | 200007 | Complete message |
| `<|message|>` | 200008 | Header/content separator |
| `<|channel|>` | 200005 | Channel designation |
| `<|return|>` | 200002 | Inference done |

### ResponseNode Schema
```typescript
{
  responseId: "resp_abc123",
  previousResponseId?: "resp_xyz789",
  userInput: string,
  assistantAnalysis?: string,  // analysis channel
  assistantFinal: string,       // final channel
  model: "gpt-oss-120b",
  status: "completed",
  created: Date,
  stopReason: "return"
}
```

---

## llama.cpp Commands

### Start Server
```bash
./llama-server \
  -m models/gpt-oss-120b-Q5_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \
  -c 4096
```

### Call Completion
```bash
curl http://localhost:8080/completion \
  -X POST \
  -H "Content-Type: application/json" \
  --data '{
    "prompt": "<|start|>user<|message|>Hello<|end|>",
    "stream": true,
    "n_predict": 2048,
    "temperature": 0.7,
    "stop": ["<|return|>", "<|end|>"]
  }'
```

---

## File Structure

```
src/
├─ lib/
│  ├─ server/
│  │  ├─ harmony/
│  │  │  ├─ builder.ts        # HarmonyPromptBuilder
│  │  │  └─ parser.ts         # HarmonyStreamParser
│  │  ├─ llamacpp/
│  │  │  └─ client.ts         # LlamaCppClient
│  │  └─ responses/
│  │     ├─ index.ts          # ResponsesAPI
│  │     └─ manager.ts        # ResponseManager
│  └─ types/
│     └─ Response.ts          # ResponseNode, Conversation
└─ routes/
   └─ conversation/
      └─ [id]/
         └─ respond/
            └─ +server.ts     # POST endpoint
```

---

## API Endpoints

### Create Response
```http
POST /conversation/{id}/respond
Content-Type: application/json

{
  "input": "User message",
  "previous_response_id": "resp_xyz"  // optional
}
```

**Returns**: NDJSON stream of MessageUpdate events

### Get Conversation
```http
GET /conversation/{id}
```

**Returns**: Conversation with responseNodes array

---

## MongoDB Schema

### Collections
```javascript
conversations
  ├─ _id: ObjectId
  ├─ model: "gpt-oss-120b"
  ├─ apiMode: "responses"
  ├─ responseNodes: ResponseNode[]
  ├─ currentResponseId: string
  └─ rootResponseId: string
```

### Indexes
```javascript
db.conversations.createIndex({ 'responseNodes.responseId': 1 });
db.conversations.createIndex({ currentResponseId: 1 });
```

---

## Environment Variables

```bash
LLAMA_CPP_URL=http://localhost:8080
LLAMA_CPP_MODEL=gpt-oss-120b
MONGODB_URL=mongodb://localhost:27017/chat-responses
RESPONSES_API_ENABLED=true
DEFAULT_REASONING_EFFORT=medium
```

---

## Docker Quick Start

```yaml
# docker-compose.yml
services:
  chat-ui:
    build: .
    ports: ["3000:3000"]
    depends_on: [mongo, llama-cpp]

  llama-cpp:
    image: ghcr.io/ggerganov/llama.cpp:server
    command: -m /models/gpt-oss-120b-Q5_K_M.gguf --port 8080 -ngl 99
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  mongo:
    image: mongo:7
    volumes: [mongo-data:/data/db]
```

```bash
docker-compose up -d
```

---

## Key Classes

### HarmonyPromptBuilder
```typescript
const builder = new HarmonyPromptBuilder()
  .addSystem("You are helpful.")
  .addUser("Hello")
  .build();
// Returns: "<|start|>system<|message|>..."
```

### HarmonyStreamParser
```typescript
const parser = new HarmonyStreamParser();
for await (const chunk of parser.parse(rawStream)) {
  if (chunk.type === 'reasoning') console.log(chunk.token);
  if (chunk.type === 'content') console.log(chunk.token);
  if (chunk.type === 'done') break;
}
```

### ResponsesAPI
```typescript
const api = new ResponsesAPI();
const stream = await api.create({
  conversationId,
  input: "What is 2+2?",
  previous_response_id: "resp_abc",
}, conversation);
```

---

## Testing Checklist

- [ ] llama.cpp server running
- [ ] MongoDB connected
- [ ] Can create conversation
- [ ] Can send message
- [ ] Streaming works
- [ ] Reasoning displayed
- [ ] Can create branch
- [ ] Response chain persists
- [ ] Docker deployment works

---

## Common Issues

**GPU OOM**: Use Q4_K_M instead of Q5_K_M
**Streaming broken**: Check stop tokens `["<|return|>", "<|end|>"]`
**MongoDB error**: Ensure MongoDB running on 27017
**Invalid format**: Verify Harmony prompt includes `<|start|>` tags

---

## Performance Tips

1. **Quantization**: Q5_K_M for quality, Q4_K_M for speed
2. **Context**: Use `-c 2048` for faster inference
3. **GPU layers**: `-ngl 99` offloads all to GPU
4. **Batch tokens**: Don't emit single character updates

---

## Quick Links

- [Full Docs](./README.md)
- [Research](./00-RESEARCH-FINDINGS.md)
- [Implementation Plan](./01-IMPLEMENTATION-PLAN.md)
- [Architecture](./02-ARCHITECTURE.md)
- [API Spec](./03-API-SPECIFICATION.md)

---

**Ready to start?** → Begin with [01-IMPLEMENTATION-PLAN.md](01-IMPLEMENTATION-PLAN.md) Phase 1
