# Responses API Implementation Documentation

> **Project**: Responses API-First Chat UI with llama.cpp and gpt-oss-120b
> **Version**: 1.0.0
> **Last Updated**: 2025-11-20

---

## Welcome

This documentation suite contains everything you need to implement a **Responses API-first chat UI** using the **OpenAI Harmony response format** with **llama.cpp** serving **gpt-oss-120b**.

This is designed as a **fork of HuggingFace chat-ui**, rebuilt from the ground up with the Responses API as a first-class citizen (not an adaptation layer).

---

## Quick Links

| Document | Purpose | Read Time |
|----------|---------|-----------|
| **[00-RESEARCH-FINDINGS](00-RESEARCH-FINDINGS.md)** | Technical research on llama.cpp, gpt-oss-120b, and Harmony format | 20 min |
| **[01-IMPLEMENTATION-PLAN](01-IMPLEMENTATION-PLAN.md)** | Step-by-step implementation guide with code examples | 45 min |
| **[02-ARCHITECTURE](02-ARCHITECTURE.md)** | System architecture, data models, and component design | 30 min |
| **[03-API-SPECIFICATION](03-API-SPECIFICATION.md)** | Complete API reference with examples | 25 min |

**Total Reading Time**: ~2 hours

---

## What You'll Build

### Overview

A modern chat interface that:
- ✅ Uses **OpenAI Responses API** semantics (response chains, not message trees)
- ✅ Implements **Harmony response format** natively
- ✅ Runs **gpt-oss-120b** locally via **llama.cpp**
- ✅ Displays **chain-of-thought reasoning** (analysis channel)
- ✅ Supports **conversation branching** via separate threads
- ✅ Streams responses in real-time
- ✅ Stores all state in **MongoDB**

### Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | SvelteKit 2.x, Svelte 5.x, TypeScript |
| **Backend** | SvelteKit API routes, Node.js |
| **LLM Server** | llama.cpp (C++) |
| **Model** | gpt-oss-120b (117B params, 5.1B active) |
| **Format** | OpenAI Harmony Response Format |
| **Database** | MongoDB 7.x |
| **Deployment** | Docker Compose |

### Key Features

#### 1. Native Harmony Format

Instead of adapting ChatML or other formats, this implementation **builds prompts in Harmony format from the ground up**:

```
<|start|>system<|message|>You are a helpful assistant.
Knowledge cutoff: June 2024
Current date: November 20, 2025
Reasoning: medium<|end|>

<|start|>user<|message|>What is quantum physics?<|end|>

<|start|>assistant<|channel|>analysis<|message|>This is a physics question about quantum mechanics. I should explain it clearly and concisely.<|end|>

<|start|>assistant<|channel|>final<|message|>Quantum physics is the study of matter and energy at the atomic and subatomic level...<|return|>
```

#### 2. Response Chains (Not Message Trees)

Traditional chat apps use a **tree structure** with messages having ancestors and children:

```
message_1
  ├─ ancestors: []
  ├─ children: [message_2a, message_2b]

message_2a (branch A)
  ├─ ancestors: [message_1]
  ├─ children: [message_3a]

message_2b (branch B)
  ├─ ancestors: [message_1]
  ├─ children: [message_3b]
```

This implementation uses **response chains**:

```
resp_1
  └─ previousResponseId: null

resp_2a (thread A)
  └─ previousResponseId: resp_1

resp_2b (thread B - new thread!)
  └─ previousResponseId: null
  └─ branchParentId: resp_1
```

Why? Because the Responses API is **linear** - you can't branch within a single OpenAI conversation thread. When users create branches, we start **new response threads**.

#### 3. Reasoning Transparency

gpt-oss-120b outputs in two channels:
- **analysis**: Internal reasoning (never shown to user in final app, but visible in UI)
- **final**: User-facing response

This app displays both, giving users insight into the model's thinking:

```
[Reasoning] This is a simple arithmetic question about addition.

[Response] The answer is 4.
```

---

## Architecture Decision: Integrated Backend

This implementation puts **all Responses API logic in the SvelteKit backend** (not a separate microservice).

### Why?

- **Simpler deployment**: One Docker container
- **Lower latency**: No network hop between UI and API logic
- **Faster development**: Single codebase
- **Easy extraction**: Can split into microservice later if needed

### System Diagram

```
┌──────────────┐
│   Browser    │
│   (Svelte)   │
└──────┬───────┘
       │ HTTPS
┌──────▼────────────────────────┐
│   SvelteKit Backend           │
│                               │
│   ┌─────────────────────┐    │
│   │ API Routes          │    │
│   │ /respond            │    │
│   └─────────┬───────────┘    │
│             │                 │
│   ┌─────────▼───────────┐    │
│   │ ResponsesAPI        │    │
│   │ (Harmony Builder,   │    │
│   │  Stream Parser)     │    │
│   └─────────┬───────────┘    │
│             │                 │
└─────────────┼─────────────────┘
              │
        ┌─────┴──────┐
        │            │
  ┌─────▼────┐  ┌────▼─────┐
  │ llama.cpp│  │ MongoDB  │
  │ (GPU)    │  │          │
  └──────────┘  └──────────┘
```

---

## Document Guide

### [00-RESEARCH-FINDINGS.md](00-RESEARCH-FINDINGS.md)

**What**: Comprehensive research on technical foundations

**Sections**:
1. llama.cpp Server API
   - Endpoints (`/completion`, `/v1/chat/completions`)
   - Parameters (temperature, n_predict, stop tokens)
   - Streaming format (SSE)

2. gpt-oss-120b Model
   - Model specifications (117B params, 5.1B active)
   - GGUF quantizations (Q4_K_M, Q5_K_M, Q6_K, Q8_0)
   - Download instructions

3. Harmony Response Format
   - Message structure
   - Special tokens (`<|start|>`, `<|end|>`, `<|channel|>`, etc.)
   - Channel types (final, analysis, commentary)
   - Tool calling format

4. Implementation Considerations
   - Prompt building strategies
   - State management
   - Streaming parsing
   - Error handling

**When to read**: Start here to understand the technical foundation.

---

### [01-IMPLEMENTATION-PLAN.md](01-IMPLEMENTATION-PLAN.md)

**What**: Step-by-step implementation guide

**Phases**:

1. **Foundation & Setup** (Week 1)
   - Fork repository
   - Download and start llama.cpp
   - Design database schemas
   - Configure environment

2. **Harmony Format Implementation** (Week 2)
   - Build HarmonyPromptBuilder
   - Build HarmonyStreamParser
   - Create llama.cpp client
   - Write tests

3. **Response Management** (Week 3)
   - Implement ResponseManager
   - Create ResponsesAPI service
   - Handle streaming
   - Manage state

4. **Frontend Adaptation** (Weeks 4-5)
   - Create `/respond` API endpoint
   - Update page components
   - Build UI for branches
   - Handle streaming updates

5. **Testing & Optimization** (Week 6)
   - Unit tests
   - Integration tests
   - End-to-end tests
   - Performance tuning

6. **Deployment & Documentation** (Weeks 7-8)
   - Docker setup
   - User guide
   - Deployment guide
   - Final testing

**When to read**: After understanding the research, use this as your implementation roadmap.

**Includes**:
- Detailed code examples
- File structure
- Testing strategies
- Docker configurations

---

### [02-ARCHITECTURE.md](02-ARCHITECTURE.md)

**What**: System architecture and design decisions

**Sections**:

1. **Data Model**
   - ResponseNode schema
   - Conversation schema
   - Response chain structure
   - Branching strategy

2. **Backend Components**
   - HarmonyPromptBuilder
   - HarmonyStreamParser
   - LlamaCppClient
   - ResponseManager
   - ResponsesAPI service

3. **Frontend Components**
   - Page component
   - ChatWindow
   - ResponseMessage
   - BranchSelector

4. **Data Flow**
   - User sends message
   - Server processes
   - llama.cpp generates
   - Stream parsing
   - Frontend updates

5. **State Management**
   - Server state (MongoDB)
   - Client state (Svelte)
   - Synchronization

**When to read**: When you need to understand how components fit together.

---

### [03-API-SPECIFICATION.md](03-API-SPECIFICATION.md)

**What**: Complete API reference

**Endpoints**:

1. `POST /conversation/{id}/respond` - Create response
2. `GET /conversation/{id}/response/{responseId}` - Get response
3. `GET /conversation/{id}` - Get conversation
4. `POST /conversations` - Create conversation
5. `GET /conversations` - List conversations
6. `PATCH /conversation/{id}` - Update conversation
7. `DELETE /conversation/{id}` - Delete conversation

**Includes**:
- Request/response formats
- Authentication
- Error handling
- Complete examples
- Rate limiting

**When to read**: When implementing API routes or integrating the frontend.

---

## Getting Started

### Prerequisites

- **Node.js** 18+ and npm
- **MongoDB** 7+
- **GPU** with 32GB+ VRAM (for Q5_K_M quantization)
  - OR 24GB+ for Q4_K_M
  - OR CPU with 64GB+ RAM (slow)
- **CUDA** 11.8+ (NVIDIA) or **Metal** (Mac)
- **Docker** (optional, for containerized deployment)

### Quick Start (Development)

1. **Clone and setup**:
```bash
git clone https://github.com/YOUR_USERNAME/chat-ui-responses.git
cd chat-ui-responses
npm install
```

2. **Download model**:
```bash
mkdir models
huggingface-cli download ggml-org/gpt-oss-120b-GGUF gpt-oss-120b-Q5_K_M.gguf --local-dir ./models
```

3. **Start llama.cpp**:
```bash
# In separate terminal
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
make LLAMA_CUDA=1  # or LLAMA_METAL=1 for Mac

./llama-server \
  -m ../models/gpt-oss-120b-Q5_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \
  -c 4096
```

4. **Start MongoDB**:
```bash
# Option 1: Docker
docker run -d -p 27017:27017 --name mongo mongo:7

# Option 2: Local installation
mongod --dbpath ./data
```

5. **Configure environment**:
```bash
cp .env.example .env
# Edit .env with your settings
```

6. **Run dev server**:
```bash
npm run dev
```

Visit http://localhost:3000

### Quick Start (Docker)

```bash
# Make sure models/ directory exists with GGUF file
docker-compose up -d

# View logs
docker-compose logs -f chat-ui

# Visit http://localhost:3000
```

---

## Project Timeline

| Phase | Duration | Deliverables |
|-------|----------|--------------|
| Research & Planning | 1 week | These docs |
| Phase 1: Foundation | 1 week | llama.cpp setup, DB schemas |
| Phase 2: Harmony | 1 week | Prompt builder, parser |
| Phase 3: Responses | 1 week | ResponsesAPI service |
| Phase 4: Frontend | 2 weeks | UI components, streaming |
| Phase 5: Testing | 1 week | All tests passing |
| Phase 6: Deployment | 2 weeks | Docker, docs, polish |
| **Total** | **8-9 weeks** | Production-ready app |

---

## Key Design Decisions

### 1. Integrated Backend (Not Microservice)

**Decision**: Put all Responses API logic in SvelteKit backend

**Rationale**:
- Simpler for single-user/small team deployment
- Lower latency
- Can extract to microservice later if needed

### 2. Response Chains (Not Message Trees)

**Decision**: Use linear response chains with `previousResponseId`

**Rationale**:
- Aligns with OpenAI Responses API model
- Simpler state management
- Better caching (OpenAI manages context)

### 3. Separate Threads for Branches

**Decision**: When user creates branch, start new OpenAI thread

**Rationale**:
- Responses API doesn't support branching
- Clean separation of alternative paths
- Each branch has independent OpenAI state

### 4. Use `/completion` Endpoint

**Decision**: Use llama.cpp `/completion` (not `/v1/chat/completions`)

**Rationale**:
- Need full control over Harmony format
- Chat completions endpoint applies its own formatting
- Want raw prompt → raw completion

### 5. Display Both Channels

**Decision**: Show both `analysis` and `final` channels in UI

**Rationale**:
- Transparency into model reasoning
- Educational value
- User can see chain-of-thought
- Can hide analysis in "production mode" if desired

---

## Success Criteria

Your implementation is complete when:

- [ ] User can create conversations
- [ ] User can send messages and get streaming responses
- [ ] Reasoning (analysis channel) is displayed separately
- [ ] User can create branches (alternative responses)
- [ ] Response chains persist in MongoDB
- [ ] llama.cpp integration is stable
- [ ] All tests passing
- [ ] Docker deployment works
- [ ] Documentation is complete

---

## Troubleshooting

### llama.cpp won't start

**Issue**: `error: failed to load model`

**Solution**:
```bash
# Check model file exists
ls -lh models/gpt-oss-120b-Q5_K_M.gguf

# Check CUDA/Metal available
nvidia-smi  # NVIDIA
# or
system_profiler SPDisplaysDataType  # Mac

# Try with fewer GPU layers
./llama-server -m model.gguf -ngl 10  # Instead of -ngl 99
```

### Streaming not working

**Issue**: No tokens appearing in UI

**Check**:
1. llama.cpp server is running: `curl http://localhost:8080/health`
2. Prompt format is correct (includes `<|start|>` tags)
3. Stop tokens are set: `["<|return|>", "<|end|>"]`
4. Browser DevTools → Network → Check streaming response

### MongoDB connection failed

**Issue**: `MongoServerError: connect ECONNREFUSED`

**Solution**:
```bash
# Check MongoDB is running
mongosh mongodb://localhost:27017

# Or start with Docker
docker run -d -p 27017:27017 mongo:7
```

### Out of memory

**Issue**: GPU OOM when loading model

**Solutions**:
1. Use smaller quantization: Q4_K_M instead of Q5_K_M
2. Reduce context window: `-c 2048` instead of `-c 4096`
3. Offload fewer layers: `-ngl 30` instead of `-ngl 99`

---

## Contributing

This is a fork/implementation guide, not a collaborative project. However, if you:
- Find errors in documentation
- Have improvement suggestions
- Want to share your implementation

Feel free to open issues or discussions in the repository.

---

## License

This documentation is provided as-is under MIT License.

The implementation will inherit the license of the forked chat-ui repository (likely Apache 2.0).

gpt-oss-120b model has its own license (see HuggingFace model card).

---

## Acknowledgments

- **OpenAI**: For gpt-oss-120b model and Harmony format
- **HuggingFace**: For chat-ui codebase foundation
- **llama.cpp**: For efficient LLM inference
- **ggerganov**: For incredible work on llama.cpp

---

## Next Steps

1. **Read the research**: Start with [00-RESEARCH-FINDINGS.md](00-RESEARCH-FINDINGS.md)
2. **Review the plan**: Check [01-IMPLEMENTATION-PLAN.md](01-IMPLEMENTATION-PLAN.md)
3. **Understand the architecture**: Read [02-ARCHITECTURE.md](02-ARCHITECTURE.md)
4. **Reference the API**: Use [03-API-SPECIFICATION.md](03-API-SPECIFICATION.md)
5. **Start building**: Follow Phase 1 in the implementation plan

Good luck building your Responses API chat UI! 🚀
