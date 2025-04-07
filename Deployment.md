**1. Deploy via Docker**

Run your app in an isolated container using Docker

- Clone the repository

```bash
git clone https://github.com/yourusername/stock-screener-algo.git
cd stock-screener-algo
```

- Build the Docker image

```bash
docker build -t stock-screener .
```

- Run the Docker container

```bash
docker run -p 8501:8501 stock-screener
```

- Visit your app Open your browser and go to: http://localhost:8501

**2. Deploy on Streamlit Cloud**

- Push this project to your GitHub repo
- Go to streamlit.io/cloud
- Click “New App”
- Connect your GitHub repo
- Set app.py as the entry point
- Click “Deploy”

✅ Done! Your app will be live and publicly accessible with a shareable URL.