# Testing Instructions - Core Integrator

## Quick Start for Testers

### Prerequisites
1. **Python 3.8+** installed
2. **pip** available

### Setup (5 minutes)

```bash
# 1. Navigate to project
cd c:\Aman\Core-Integrator-Sprint-1.1-

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start server
python main.py
```

Server will start at: `http://localhost:8001`

---

## Testing Endpoints

### 1. Health Check (Verify System is Running)

```bash
GET http://localhost:8001/system/health
```

**Expected Response:**
```json
{
  "status": "healthy",
  "components": {
    "database": "healthy",
    "gateway": "healthy",
    "modules": 4
  }
}
```

---

### 2. System Diagnostics

```bash
GET http://localhost:8001/system/diagnostics
```

**Expected Response:**
```json
{
  "modules": {
    "finance": "FinanceAgent",
    "education": "EducationAgent",
    "creator": "CreatorAgent",
    "sample_text": "SampleTextModule"
  },
  "memory": {
    "total_interactions": 0,
    "unique_users": 0,
    "db_path": "db/context.db"
  },
  "security": {
    "nonce_store_enabled": true,
    "sspl_middleware": true
  },
  "version": "1.0.0"
}
```

---

### 3. Sample Text Module (Basic Test)

```bash
POST http://localhost:8001/core
Content-Type: application/json

{
  "module": "sample_text",
  "intent": "generate",
  "user_id": "test_user_001",
  "data": {
    "text": "Hello World! This is a test message."
  }
}
```

**Expected Response:**
```json
{
  "status": "success",
  "message": "Text processed successfully",
  "result": {
    "word_count": 7,
    "char_count": 37,
    "processed_text": "Hello World! This is a test message."
  }
}
```

---

### 4. Finance Agent Test

```bash
POST http://localhost:8001/core
Content-Type: application/json

{
  "module": "finance",
  "intent": "generate",
  "user_id": "test_user_001",
  "data": {
    "report_type": "quarterly",
    "period": "Q4 2024"
  }
}
```

**Expected Response:**
```json
{
  "status": "success",
  "message": "Finance report generated",
  "result": {
    "report_type": "quarterly",
    "period": "Q4 2024"
  }
}
```

---

### 5. Education Agent Test

```bash
POST http://localhost:8001/core
Content-Type: application/json

{
  "module": "education",
  "intent": "generate",
  "user_id": "test_user_001",
  "data": {
    "topic": "Python programming",
    "level": "beginner"
  }
}
```

**Expected Response:**
```json
{
  "status": "success",
  "message": "Educational content generated",
  "result": {
    "topic": "Python programming",
    "level": "beginner"
  }
}
```

---

### 6. Get User Context (Memory Test)

After making 2-3 requests above, check context:

```bash
GET http://localhost:8001/get-context?user_id=test_user_001
```

**Expected Response:**
```json
[
  {
    "module": "education",
    "timestamp": "2024-12-05T10:30:00",
    "request": {...},
    "response": {...}
  },
  {
    "module": "finance",
    "timestamp": "2024-12-05T10:29:00",
    "request": {...},
    "response": {...}
  },
  {
    "module": "sample_text",
    "timestamp": "2024-12-05T10:28:00",
    "request": {...},
    "response": {...}
  }
]
```

---

### 7. Get Full History

```bash
GET http://localhost:8001/get-history?user_id=test_user_001
```

**Expected Response:** Array of all interactions (up to 5 per module)

---

### 8. API Documentation

Open in browser:
```
http://localhost:8001/docs
```

Interactive Swagger UI with all endpoints documented.

---

## Common Test Scenarios

### Scenario 1: Basic Flow
1. Health check → Should return healthy
2. Make sample_text request → Should process text
3. Get context → Should show last interaction

### Scenario 2: Multiple Modules
1. Make finance request
2. Make education request
3. Make sample_text request
4. Get history → Should show all 3 interactions

### Scenario 3: Memory Isolation
1. Make 3 finance requests with user_id="user_a"
2. Make 3 education requests with user_id="user_a"
3. Get history for user_a → Should show 6 total (3 finance + 3 education)

### Scenario 4: Memory Limit
1. Make 6 finance requests with same user_id
2. Get history → Should only show last 5 finance interactions

---

## Error Testing

### Test Invalid Module
```bash
POST http://localhost:8001/core
{
  "module": "invalid_module",
  "intent": "generate",
  "user_id": "test",
  "data": {}
}
```

**Expected:** 200 OK with error status in response body
```json
{
  "status": "error",
  "message": "Unknown module: invalid_module",
  "result": {}
}
```

### Test Missing Fields
```bash
POST http://localhost:8001/core
{
  "module": "sample_text"
}
```

**Expected:** 422 Unprocessable Entity (Pydantic validation error)

---

## Using Postman

1. Import `postman_collection.json`
2. Collection includes all endpoints with examples
3. Variable `{{base_url}}` = `http://localhost:8001`

---

## Running Automated Tests

```bash
# Run all tests
pytest tests/ -v

# Run specific test file
pytest tests/test_memory_chain.py -v

# Run with coverage
pytest tests/ --cov=. --cov-report=html
```

**Expected:** All tests should pass (12/12)

---

## Troubleshooting

### Server won't start
- Check Python is installed: `python --version`
- Check dependencies: `pip install -r requirements.txt`
- Check port 8001 is free: `netstat -ano | findstr :8001`

### Database errors
- Delete `db/context.db` and restart
- Check `db/` directory exists

### Module not loading
- Check `/system/diagnostics` for loaded modules
- Review logs in `logs/bridge/` (if directory exists)

### SSPL errors (signature verification)
- Set environment variable: `SSPL_ENABLED=false`
- Or create `.env` file with `SSPL_ENABLED=false`

---

## Expected Test Results

✅ All endpoints return 200 OK (except validation errors return 422)  
✅ Health check shows "healthy"  
✅ Diagnostics shows 4 modules loaded  
✅ Sample text returns word count  
✅ Context returns last 3 interactions  
✅ History respects 5-entry limit per module  
✅ Cross-module isolation maintained  
✅ All automated tests pass (12/12)

---

## Configuration for Testing

**Disable SSPL (Recommended for Testing):**

Create `.env` file:
```
SSPL_ENABLED=false
```

Or set environment variable:
```bash
# Windows
set SSPL_ENABLED=false

# Linux/Mac
export SSPL_ENABLED=false
```

---

## Support

- **API Docs:** http://localhost:8001/docs
- **Health Check:** http://localhost:8001/system/health
- **Diagnostics:** http://localhost:8001/system/diagnostics
- **Logs:** `logs/bridge/` directory

---

## Test Checklist

- [ ] Server starts without errors
- [ ] Health endpoint returns healthy
- [ ] Diagnostics shows 4 modules
- [ ] Sample text module works
- [ ] Finance agent works
- [ ] Education agent works
- [ ] Context retrieval works
- [ ] History retrieval works
- [ ] Memory limit enforced (5 per module)
- [ ] Cross-module isolation works
- [ ] Invalid module returns error (not crash)
- [ ] All automated tests pass

**If all items checked: ✅ SYSTEM READY**
