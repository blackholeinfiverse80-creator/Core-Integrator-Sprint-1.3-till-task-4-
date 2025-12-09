# Tester Quick Start Guide

## 🚀 Get Started in 3 Steps

### Step 1: Validate Setup
```bash
python validate_setup.py
```
This checks if everything is ready. Fix any ❌ errors before proceeding.

### Step 2: Start Server
```bash
python main.py
```
Server starts at `http://localhost:8001`

### Step 3: Test
Open browser: `http://localhost:8001/docs`

---

## 📋 Quick Test Checklist

### Basic Tests (5 minutes)

1. **Health Check**
   ```
   GET http://localhost:8001/system/health
   ```
   ✅ Should return: `{"status": "healthy"}`

2. **Simple Request**
   ```
   POST http://localhost:8001/core
   {
     "module": "sample_text",
     "intent": "generate",
     "user_id": "tester",
     "data": {"text": "Hello World"}
   }
   ```
   ✅ Should return word count

3. **Check Context**
   ```
   GET http://localhost:8001/get-context?user_id=tester
   ```
   ✅ Should show your previous request

---

## 🧪 Test Scenarios

### Scenario 1: All Modules Work
Test each module:
- `sample_text` - Text processing
- `finance` - Financial reports
- `education` - Educational content
- `creator` - Content creation

### Scenario 2: Memory Works
1. Make 3 requests with same user_id
2. Check context → Should show last 3
3. Make 3 more requests (6 total)
4. Check history → Should show only last 5

### Scenario 3: Error Handling
1. Send invalid module name → Should return error (not crash)
2. Send missing fields → Should return validation error
3. Send malformed JSON → Should return 422 error

---

## 🔧 Configuration

**For Easy Testing (No Security):**

Create `.env` file:
```
SSPL_ENABLED=false
```

This disables signature verification for testing.

---

## 📊 Expected Results

| Test | Expected Result |
|------|----------------|
| Health check | "healthy" status |
| Diagnostics | 4 modules loaded |
| Sample text | Returns word count |
| Finance | Returns report data |
| Education | Returns content |
| Context | Shows last 3 interactions |
| History | Shows up to 5 per module |
| Invalid module | Error message (not crash) |

---

## 🐛 Common Issues

### Issue: Server won't start
**Fix:** 
- Check Python installed: `python --version`
- Install dependencies: `pip install -r requirements.txt`

### Issue: Port already in use
**Fix:**
- Stop other services on port 8001
- Or change port in `main.py` (last line)

### Issue: Database errors
**Fix:**
- Delete `db/context.db`
- Restart server

### Issue: Module not found
**Fix:**
- Check `/system/diagnostics` for loaded modules
- Verify module has `config.json` and `module.py`

---

## 📁 Important Files

- **TESTING_INSTRUCTIONS.md** - Detailed test cases
- **postman_collection.json** - Import into Postman
- **validate_setup.py** - Pre-flight checks
- **README.md** - Full documentation

---

## ✅ Success Criteria

Your testing is successful if:
- [ ] Server starts without errors
- [ ] Health check returns healthy
- [ ] All 4 modules work (sample_text, finance, education, creator)
- [ ] Context memory works (stores last 3)
- [ ] History respects 5-entry limit
- [ ] Invalid requests return errors (don't crash)
- [ ] API docs accessible at /docs

---

## 🆘 Need Help?

1. Check **TESTING_INSTRUCTIONS.md** for detailed steps
2. Run `python validate_setup.py` to diagnose issues
3. Check `/system/diagnostics` for system status
4. Review logs in `logs/bridge/` (if exists)

---

## 🎯 Quick Commands

```bash
# Validate setup
python validate_setup.py

# Start server
python main.py

# Run tests
pytest tests/ -v

# Check health
curl http://localhost:8001/system/health

# View docs
# Open: http://localhost:8001/docs
```

---

**Ready to test? Run `python validate_setup.py` first!**
