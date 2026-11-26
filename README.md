# devops-practical

Small Flask web app set up with pytest, GitHub Actions CI, Docker packaging, local Kubernetes manifests (Minikube), and dynamic port binding for Render.

## Local Setup

Requires Python 3.9+.

```bash
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
pytest
python app.py
```

The app runs on `http://localhost:5000` by default, or uses the `PORT` environment variable if set.

## Push to GitHub

1. Create an empty public repository on GitHub named `devops-practical`.
2. Link this repo and push `main`:

```bash
git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/devops-practical.git
git push -u origin main
```

Every push to `main` triggers `.github/workflows/ci.yml` to install dependencies and run `pytest`.

## Docker Build & Registry Push

Build and run locally:

```bash
docker build -t flask-app:v1 .
docker run -p 5000:5000 flask-app:v1
```

Tag and push to Docker Hub so Kubernetes can pull the image:

```bash
docker login
docker tag flask-app:v1 <YOUR-DOCKERHUB-USERNAME>/flask-app:v1
docker push <YOUR-DOCKERHUB-USERNAME>/flask-app:v1
```

## Kubernetes (Minikube)

1. Replace `<YOUR-DOCKERHUB-USERNAME>` in `k8s/deployment.yaml` with your Docker Hub username.
2. Start Minikube and apply the manifests:

```bash
minikube start --driver=docker
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods -w
```

3. Open the exposed NodePort service:

```bash
minikube service flask-service
```

### Self-Healing Check

List running pods and delete one to verify the Deployment brings a replacement pod back up to keep 2 replicas running:

```bash
kubectl get pods
kubectl delete pod <pod-name>
kubectl get pods
```

## Continuous Deployment on Render

1. On [Render](https://render.com), click **New +** -> **Web Service** -> **Build and deploy from a Git repository**.
2. Connect the `devops-practical` GitHub repository.
3. Use these settings:
   - **Branch**: `main`
   - **Runtime**: `Docker`
   - **Instance Type**: `Free`
4. Click **Create Web Service**. Render builds the image from `Dockerfile` and injects `PORT` at runtime. Any new commit pushed to `main` runs CI on GitHub and triggers a fresh deploy on Render.
