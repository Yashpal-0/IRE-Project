# How to Start Elasticsearch

## Option 1: Using Docker (Recommended - Easiest)

### Windows PowerShell:
```powershell
# Start Elasticsearch in Docker
docker run -d --name elasticsearch -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" -e "xpack.security.enabled=false" elasticsearch:8.0.0
```

### Check if it's running:
```powershell
# Check if container is running
docker ps

# Test Elasticsearch
curl http://localhost:9200
```

### Stop Elasticsearch:
```powershell
docker stop elasticsearch
docker rm elasticsearch
```

---

## Option 2: Download and Run Locally

1. **Download Elasticsearch:**
   - Go to: https://www.elastic.co/downloads/elasticsearch
   - Download the Windows ZIP file
   - Extract it to a folder (e.g., `C:\elasticsearch`)

2. **Run Elasticsearch:**
   ```powershell
   # Navigate to Elasticsearch directory
   cd C:\elasticsearch\elasticsearch-8.0.0\bin
   
   # Run Elasticsearch
   .\elasticsearch.bat
   ```

3. **Verify it's running:**
   - Open browser: http://localhost:9200
   - You should see JSON response with cluster info

---

## Option 3: Using WSL (Windows Subsystem for Linux)

If you have WSL installed:

```bash
# In WSL terminal
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.0.0-linux-x86_64.tar.gz
tar -xzf elasticsearch-8.0.0-linux-x86_64.tar.gz
cd elasticsearch-8.0.0
./bin/elasticsearch
```

---

## Quick Test

After starting Elasticsearch, test it:

```powershell
# PowerShell
Invoke-WebRequest -Uri http://localhost:9200 -UseBasicParsing

# Or in Python (in your notebook):
import requests
response = requests.get("http://localhost:9200")
print(response.json())
```

You should see output like:
```json
{
  "name": "...",
  "cluster_name": "elasticsearch",
  "cluster_uuid": "...",
  "version": {
    "number": "8.0.0"
  }
}
```

---

## Troubleshooting

### Port 9200 already in use:
```powershell
# Find what's using port 9200
netstat -ano | findstr :9200

# Kill the process (replace PID with actual process ID)
taskkill /PID <PID> /F
```

### Elasticsearch won't start:
- Make sure Java is installed (Elasticsearch requires Java)
- Check if port 9200 is available
- Check Elasticsearch logs in `logs/` directory

### Connection refused:
- Wait a few seconds after starting - Elasticsearch takes time to initialize
- Check firewall settings
- Make sure Elasticsearch is actually running

---

## For This Project

Once Elasticsearch is running on `localhost:9200`, you can:

1. Run the notebook cells
2. The `ElasticsearchBaseline` class will automatically connect to it
3. No additional configuration needed if using default settings

