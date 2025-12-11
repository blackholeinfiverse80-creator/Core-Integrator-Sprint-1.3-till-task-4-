# MongoDB Setup Guide - Core Integrator

## Current Status
- ✅ **SQLite** - Default, working
- ✅ **MongoDB Adapter** - Implemented, ready to use
- ⏳ **MongoDB Server** - Needs installation

## MongoDB Installation

### Option 1: MongoDB Community Server (Local)

1. **Download MongoDB:**
   - Visit: https://www.mongodb.com/try/download/community
   - Select Windows, Version 7.0+
   - Download MSI installer

2. **Install MongoDB:**
   ```bash
   # Run the MSI installer
   # Choose "Complete" installation
   # Install as Windows Service
   ```

3. **Start MongoDB:**
   ```bash
   # MongoDB should start automatically as a service
   # Or manually start:
   net start MongoDB
   ```

4. **Verify Installation:**
   ```bash
   # Open Command Prompt
   mongosh
   # Should connect to MongoDB shell
   ```

### Option 2: MongoDB Atlas (Cloud)

1. **Create Account:**
   - Visit: https://www.mongodb.com/atlas
   - Sign up for free tier

2. **Create Cluster:**
   - Choose free M0 cluster
   - Select region (closest to you)
   - Create cluster

3. **Get Connection String:**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy connection string

## Enable MongoDB in Core Integrator

### Step 1: Install Python MongoDB Driver
```bash
pip install pymongo
```

### Step 2: Configure Environment
Edit `.env` file:
```bash
# Enable MongoDB
USE_MONGODB=true

# Local MongoDB
MONGODB_CONNECTION_STRING=mongodb://localhost:27017
MONGODB_DATABASE_NAME=core_integrator

# OR Atlas MongoDB (replace with your connection string)
# MONGODB_CONNECTION_STRING=mongodb+srv://username:password@cluster.mongodb.net/
```

### Step 3: Test MongoDB Connection
```bash
python -c "
from db.mongodb_adapter import MongoDBAdapter
try:
    adapter = MongoDBAdapter()
    print('✅ MongoDB connection successful')
    adapter.close()
except Exception as e:
    print(f'❌ MongoDB connection failed: {e}')
"
```

### Step 4: Start Core Integrator
```bash
python main.py
```

## Database Migration (SQLite → MongoDB)

### Migration Script
```python
# migrate_to_mongodb.py
from db.memory import ContextMemory
from db.mongodb_adapter import MongoDBAdapter

def migrate_sqlite_to_mongodb():
    # Read from SQLite
    sqlite_adapter = ContextMemory("db/context.db")
    
    # Write to MongoDB
    mongo_adapter = MongoDBAdapter()
    
    # Get all users (you'll need to implement this)
    # For now, manual migration per user:
    user_ids = ["user1", "user2"]  # Replace with actual user IDs
    
    for user_id in user_ids:
        history = sqlite_adapter.get_user_history(user_id)
        for entry in history:
            mongo_adapter.store_interaction(
                user_id,
                entry["request"],
                entry["response"]
            )
    
    print("Migration complete")

if __name__ == "__main__":
    migrate_sqlite_to_mongodb()
```

## MongoDB Schema

### Collections Created:
```javascript
// core_integrator.interactions
{
  "_id": ObjectId("..."),
  "user_id": "user123",
  "module": "sample_text", 
  "timestamp": ISODate("2024-12-05T10:30:00Z"),
  "request_data": {
    "module": "sample_text",
    "intent": "generate",
    "data": {"text": "Hello"}
  },
  "response_data": {
    "status": "success",
    "result": {"word_count": 1}
  }
}
```

### Indexes Created:
```javascript
// Compound index for user/module queries
db.interactions.createIndex({
  "user_id": 1,
  "module": 1,
  "timestamp": -1
})

// Timestamp index for sorting
db.interactions.createIndex({"timestamp": -1})
```

## Adapter Comparison

| Feature | SQLite | MongoDB |
|---------|--------|---------|
| Setup | ✅ Simple | ⚠️ Requires server |
| Performance | ✅ Fast (local) | ✅ Fast (indexed) |
| Scalability | ❌ Single file | ✅ Horizontal scaling |
| Queries | ❌ Basic SQL | ✅ Rich queries |
| Cloud Ready | ❌ File-based | ✅ Atlas cloud |
| Memory Limit | ✅ 5 per user/module | ✅ 5 per user/module |

## Configuration Priority

The system chooses adapters in this order:
1. **MongoDB** (if `USE_MONGODB=true` and pymongo installed)
2. **Noopur Remote** (if `INTEGRATOR_USE_NOOPUR=true`)
3. **SQLite** (default fallback)

## Testing MongoDB

### Run MongoDB Tests
```bash
# Install MongoDB first, then:
python -m pytest tests/test_mongodb_adapter.py -v
```

### Test with Real MongoDB
```bash
# Start MongoDB server, then:
python -c "
from db.mongodb_adapter import MongoDBAdapter
adapter = MongoDBAdapter()
adapter.store_interaction('test_user', 
    {'module': 'test', 'data': {}}, 
    {'status': 'success'})
history = adapter.get_user_history('test_user')
print(f'Stored and retrieved {len(history)} interactions')
adapter.close()
"
```

## Production Recommendations

### For Development:
- Use **SQLite** (default) - simple, no setup required

### For Production:
- Use **MongoDB Atlas** - managed, scalable, reliable
- Configure connection pooling
- Enable authentication
- Set up monitoring

### For Enterprise:
- Self-hosted MongoDB cluster
- Replica sets for high availability
- Sharding for horizontal scaling

## Troubleshooting

### Common Issues:

1. **"pymongo not installed"**
   ```bash
   pip install pymongo
   ```

2. **"Connection refused"**
   - Check MongoDB server is running
   - Verify connection string
   - Check firewall settings

3. **"Authentication failed"**
   - Verify username/password in connection string
   - Check database permissions

4. **Performance issues**
   - Ensure indexes are created
   - Monitor query performance
   - Consider connection pooling

## Current Status: Ready to Use

✅ **MongoDB adapter implemented**  
✅ **Configuration ready**  
✅ **Tests written**  
⏳ **Waiting for MongoDB server installation**

To enable MongoDB, just install MongoDB server and set `USE_MONGODB=true` in `.env`!