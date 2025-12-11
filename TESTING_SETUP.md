# Core Integrator Testing Setup Guide

## Quick Start

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Setup Environment**
   ```bash
   cp .env.template .env
   # Add credentials from credentials.txt to .env file
   ```

3. **Start Server**
   ```bash
   python main.py
   ```

4. **Test Security**
   ```bash
   python test_security_simple.py
   ```

## Database Testing

### MongoDB Atlas (Primary)
- Set `USE_MONGODB=true` in .env
- Add MongoDB connection string from credentials.txt
- Test: `python test_security_mongodb.py`

### SQLite (Fallback)
- Set `USE_MONGODB=false` in .env
- Automatic fallback if MongoDB unavailable
- Database files created in `db/` folder

### Noopur Integration (Optional)
- Set `INTEGRATOR_USE_NOOPUR=true` in .env
- Add Noopur API key from credentials.txt
- Start Noopur service on localhost:5001

## Security Testing

### SSPL Phase III Security
- **Enabled**: `SSPL_ENABLED=true`
- **Disabled**: `SSPL_ENABLED=false` (for basic testing)

### Test Commands
```bash
# Basic security test
python test_security_simple.py

# Full security + MongoDB test
python security_client.py

# Manual API test
curl -X POST http://localhost:8001/core \
  -H "Content-Type: application/json" \
  -d '{"module":"sample_text","intent":"generate","user_id":"test","data":{"text":"test"}}'
```

## API Endpoints

### Core Endpoints
- `POST /core` - Main processing endpoint
- `GET /get-context?user_id=USER` - Retrieve user context
- `GET /system/health` - System health check
- `GET /system/diagnostics` - System diagnostics
- `GET /system/logs/latest` - Recent logs

### Available Modules
- `sample_text` - Text processing
- `finance` - Financial reports
- `education` - Educational content
- `creator` - Content creation

## Testing Scenarios

1. **Security ON + MongoDB**: Full production setup
2. **Security OFF + MongoDB**: Database testing without signatures
3. **Security ON + SQLite**: Security testing with local database
4. **Security OFF + SQLite**: Basic functionality testing

## Troubleshooting

- **Port 8001 in use**: Kill existing process or change port in main.py
- **MongoDB connection failed**: Check connection string in .env
- **Security validation failed**: Ensure all SSPL headers are present
- **Module not found**: Check modules/ directory structure