# Deploying OpenWA on Hugging Face Spaces (Docker SDK)

This repository is fully configured for deployment on **Hugging Face Spaces** using Docker with **Traefik** and the custom [Dockerfile.huggingface](</Dockerfile.huggingface>).

## Quick Deployment Steps

1. **Create a New Space**:
   - Go to [Hugging Face Spaces](https://huggingface.co/spaces) and click **Create new Space**.
   - Set Space name, visibility, and choose **Docker** as the Space SDK.
   - Choose your hardware tier (CPU basic or higher).

2. **Files included for HF Spaces**:
   - `Dockerfile.huggingface`: Configured to run on Hugging Face's default port **`7860`**.
   - `docker-compose.huggingface.yml`: Includes **Traefik** and OpenWA with persistent volume mounts.

3. **Configure Environment Variables** (in your HF Space Settings -> Variables and Secrets):
   - `PORT`: `7860`
   - `NODE_ENV`: `production`
   - `DATABASE_TYPE`: `sqlite`
   - `DATABASE_NAME`: `./data/openwa.sqlite`
   - `AUTO_START_SESSIONS`: `true`
   - `SERVE_DASHBOARD`: `true`

4. **Push to HF Space**:
   ```bash
   git remote add hf https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME
   git push hf main
   ```
