# Core-Integrator v1.0 - Sovereign Edition

**Unified Backend Bridge** - A Sovereign-aligned FastAPI orchestration platform for managing multiple AI agents and modules with enterprise-grade security, observability, and dynamic module loading.

## Overview

Core-Integrator provides a production-ready gateway for routing requests to specialized agents (Finance, Education, Creator) and custom modules with:

- 🔒 **SSPL Phase III Security** - Ed25519 signature verification, nonce-based replay protection
- 🧠 **Context-Aware Memory** - Deterministic 5-entry retention per user/module
- 🔌 **Dynamic Module Loading** - Auto-discovery and registration
- 📊 **Full Observability** - Health checks, diagnostics, structured logging
- 🔄 **Cross-Agent Routing** - Seamless integration with Noopur backend
- ✅ **Production Ready** - Complete test coverage, error handling, API docs

## Quick Start

```bash
git clone <repository-url>
cd Core-Integrator-Sprint-1.1-
pip install -r requirements.txt
python main.py
```

Server starts at: `http://localhost:8001`  
API Docs: `http://localhost:8001/docs`  
Health Check: `http://localhost:8001/system/health`

## Architecture

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ POST /core
       ▼
┌─────────────────────────────────┐
│  SSPL Security Middleware       │
│  (Signature + Nonce + Timestamp)│
└──────────┬──────────────────────┘
           ▼
┌─────────────────────────────────┐
│       Gateway Router            │
│  - Context Retrieval            │
│  - Agent/Module Routing         │
│  - Response Normalization       │
└──────────┬──────────────────────┘
           ▼
    ┌──────┴──────┐
    │             │
┌───▼───┐    ┌────▼────┐
│Agents │    │ Modules │
│Finance│    │ Sample  │
│Edu    │    │ Text    │
│Creator│    │ Custom  │
└───┬───┘    └────┬────┘
    │             │
    └──────┬──────┘
           ▼
┌─────────────────────────────────┐
│    Memory Layer (Adapter)       │
│  SQLite / MongoDB / Noopur      │
└─────────────────────────────────┘
```

## Quick Module Integration

Add a new module in **3 simple steps**:

### Step 1: Create Module Structure
```bash
mkdir modules/calculator
```

### Step 2: Implement BaseModule (30 seconds)
```python
# modules/calculator/module.py
from typing import Dict, Any, List
from modules.base import BaseModule

class CalculatorModule(BaseModule):
    def process(self, data: Dict[str, Any], context: List[Dict[str, Any]] = None) -> Dict[str, Any]:
        a = data.get("a", 0)
        b = data.get("b", 0)
        return {"sum": a + b}
```

### Step 3: Add config.json (15 seconds)
```json
{
  "name": "calculator",
  "version": "1.0.0",
  "description": "Simple calculator module"
}
```

**Restart & Test:**
```bash
python main.py

# Test request
curl -X POST http://localhost:8001/core \
  -H "Content-Type: application/json" \
  -d '{"module":"calculator","intent":"generate","user_id":"test","data":{"a":5,"b":3}}'
```

**Response:**
```json
{
  "status": "success",
  "message": "Module processed successfully",
  "result": {"sum": 8}
}
```

## Core Features

### 1. Dynamic Module Loading

Modules are auto-discovered at startup:
- Scans `modules/` directory
- Validates `config.json` (requires `name` and `version`)
- Imports and registers BaseModule implementations
- Reports health status via `/system/diagnostics`

### 2. SSPL Phase III Security

**Request Signing:**
```
X-SSPL-Signature: <base64_ed25519_signature>
X-SSPL-Timestamp: <unix_timestamp>
X-SSPL-Nonce: <unique_nonce>
X-SSPL-Public-Key: <base64_public_key>
```

**Protection:**
- Ed25519 signature verification
- 5-minute timestamp window
- Nonce-based replay prevention
- Audit chain logging

### 3. Context-Aware Memory

**Deterministic Retention:**
- Last 5 entries per user per module
- `ORDER BY timestamp DESC, id DESC LIMIT 5`
- Cross-module isolation
- SQLite with MongoDB adapter ready

**Context Injection:**
- Last 3 interactions provided to agents
- Enables stateful processing
- User-scoped history

### 4. Observability

**Endpoints:**
- `GET /system/health` - Component health status
- `GET /system/diagnostics` - Module registry, memory stats, security status
- `GET /system/logs/latest` - Recent log entries

**Structured Logging:**
- JSONL format in `logs/bridge/`
- Request/response tracking
- Error chain capture

## Agents & Modules

### Agents (Complex Workflows)
- **Finance Agent**: Financial reports, analysis, reviews
- **Education Agent**: Educational content processing  
- **Creator Agent**: Content creation with Noopur integration

### Modules (Simple Processing)
- **Sample Text Module**: Text processing and word counting
- **Custom Modules**: Auto-discovered from `modules/` directory

See [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md) for module development.

## API Endpoints

### Core Processing
- `POST /core` - Main processing endpoint (SSPL protected)

### Memory & Context
- `GET /get-history?user_id=X` - Full user interaction history
- `GET /get-context?user_id=X` - Recent context (last 3 interactions)

### System Observability
- `GET /` - API information
- `GET /system/health` - Health check
- `GET /system/diagnostics` - System diagnostics
- `GET /system/logs/latest?limit=50` - Recent logs

### Documentation
- `GET /docs` - Interactive API documentation (Swagger UI)
- `GET /redoc` - Alternative API documentation

## Configuration

**Environment Variables:**
```bash
DB_PATH=db/context.db                    # SQLite database path
NOOPUR_BASE_URL=http://localhost:5001    # Noopur backend URL
INTEGRATOR_USE_NOOPUR=false              # Enable Noopur integration
NOOPUR_API_KEY=                          # Noopur API key
```

## Testing

**Run Full Test Suite:**
```bash
pytest tests/ -v
```

**Test Coverage:**
- ✅ Memory chain and isolation
- ✅ Module loading and validation
- ✅ SSPL signature verification
- ✅ Nonce store replay protection
- ✅ Creator pipeline integration
- ✅ Module execution

**Import Postman Collection:**
- File: `postman_collection.json`
- Contains all endpoints with examples

## Documentation

- **[DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md)** - Module development guide
- **[DEMO_SCRIPT.md](DEMO_SCRIPT.md)** - Demo presentation script
- **[TESTING_GUIDE.md](TESTING_GUIDE.md)** - Testing procedures
- **[POSTMAN_TEST_GUIDE.md](POSTMAN_TEST_GUIDE.md)** - API testing guide

## Production Deployment

**Pre-flight Checklist:**
- [ ] Run full test suite: `pytest tests/`
- [ ] Check health: `GET /system/health`
- [ ] Review diagnostics: `GET /system/diagnostics`
- [ ] Verify all modules loaded
- [ ] Test SSPL signature flow
- [ ] Configure environment variables
- [ ] Set up log rotation
- [ ] Enable Noopur integration (if needed)

**Deployment:**
```bash
# Production server
uvicorn main:app --host 0.0.0.0 --port 8001 --workers 4

# With SSL
uvicorn main:app --host 0.0.0.0 --port 8001 --ssl-keyfile key.pem --ssl-certfile cert.pem
```

## Sovereign Alignment

This integrator follows Sovereign architecture principles:
- **Deterministic**: Predictable behavior, reproducible results
- **Auditable**: Full request/response logging, signature chains
- **Modular**: Clean contracts, isolated components
- **Secure**: SSPL Phase III compliance, cryptographic verification
- **Observable**: Health monitoring, diagnostics, structured logs

## Support & Troubleshooting

**Common Issues:**

1. **Module not loading?**
   - Check `config.json` has `name` and `version`
   - Verify BaseModule inheritance
   - Review `/system/diagnostics`

2. **Security errors?**
   - Verify signature generation (see DEVELOPER_GUIDE.md)
   - Check timestamp within 5-minute window
   - Ensure nonce is unique

3. **Memory issues?**
   - Check database connectivity: `/system/health`
   - Verify user_id provided in requests
   - Review retention with `/get-history`

**Logs Location:** `logs/bridge/`  
**Database:** `db/context.db`, `db/nonce_store.db`

## License

MIT License

## Version History

**v1.0.0 (Sovereign Edition)** - December 2024
- ✅ SSPL Phase III security
- ✅ Dynamic module loading
- ✅ Context-aware memory
- ✅ Full observability
- ✅ Noopur integration
- ✅ Production ready
