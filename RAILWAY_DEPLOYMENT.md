# Railway Deployment Guide for Sentiment Analysis App

## Current Port Configuration:
- **Flask API**: Port 5000 (modified to use Railway's $PORT)
- **Streamlit App**: Port 8501 (default)

## Files Created for Railway Deployment:

### For Flask API Deployment:
1. `requirements_complete.txt` - All required dependencies
2. `Procfile` - Tells Railway how to start Flask app
3. `railway.yaml` - Railway configuration
4. Modified `sentiment_api.py` to use Railway's PORT variable

### For Streamlit App Deployment:
1. `Procfile_streamlit` - For Streamlit deployment

## Railway Deployment Steps:

### Option A: Deploy Flask API
1. **Rename files**:
   ```bash
   mv requirements_complete.txt requirements.txt
   # Keep Procfile as is
   ```

2. **Push to GitHub** and connect to Railway

3. **Set Environment Variables** (if needed):
   - No special variables required for basic deployment

### Option B: Deploy Streamlit App
1. **Rename files**:
   ```bash
   mv Procfile_streamlit Procfile
   # Keep existing requirements.txt
   ```

2. **Push to GitHub** and connect to Railway

## Railway Commands:
```bash
# Login to Railway
railway login

# Link project
railway link

# Deploy
railway up
```

## Testing URLs after deployment:
- **Flask API**: `https://your-app.railway.app/health`
- **Streamlit**: `https://your-app.railway.app`

## Notes:
- Railway automatically assigns a PORT environment variable
- Both apps are configured to use Railway's PORT
- Choose either Flask API OR Streamlit for deployment (not both on same service)