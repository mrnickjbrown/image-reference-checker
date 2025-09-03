# Image Reference Checker — Render Deployment

This package is ready to deploy directly to [Render](https://render.com).

## 🚀 Deployment Steps

1. Sign up / log in at https://render.com
2. In your dashboard, click **New + → Web Service**
3. Upload this project (unzipped folder) or connect a GitHub repo containing it.
4. Render will detect the `Dockerfile` automatically.
5. Set the following values:
   - **Environment**: Docker
   - **Port**: 8080
6. Click **Deploy Web Service**.
7. Wait ~5–8 minutes for build.
8. When complete, your app will be live at a URL like:

   ```
   https://image-reference-checker.onrender.com
   ```

## 🛠 Local Testing (Optional)

```bash
docker-compose up --build
```
Then open: http://localhost:8080