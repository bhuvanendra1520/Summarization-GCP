# Kubernetes Text Summarization

A Flask-based service that extracts and summarizes key information from research documents. Deployed on **Google Kubernetes Engine (GKE)** with MongoDB and Google Generative AI integration.

---

## Features
- Summarize research papers (PDF or text)
- Store results in MongoDB
- Optional: Google Generative AI for improved summaries
- Docker + Kubernetes deployment on GKE

---

## Tech Stack
- Python + Flask  
- Docker  
- Kubernetes (GKE)  
- MongoDB  
- Google Generative AI API  

---

## Setup

### Prerequisites
- Google Cloud Project with billing enabled  
- `gcloud`, `kubectl`, and Docker installed  
- Service account JSON key  
- MongoDB URI & Google API key (optional)  

### Environment Variables
```env
MONGODB_URI=mongodb+srv://<your-uri>
GOOGLE_API_KEY=<your-api-key>
GOOGLE_APPLICATION_CREDENTIALS=/var/secrets/google/key.json
PORT=8080
```

### Run Locally

```
pip install -r requirements.txt
export MONGODB_URI="your-mongodb-uri"
flask --app app run --host=0.0.0.0 --port=8080
```

### Build & Push Image

```
gcloud builds submit --tag gcr.io/<project-id>/flask-app:latest
```

### Deploy on GKE

```
# Create cluster
gcloud container clusters create my-cluster --zone us-central1-a --num-nodes 2
gcloud container clusters get-credentials my-cluster --zone us-central1-a

# Create secrets
kubectl create secret generic google-cloud-key-secret --from-file=key.json=flaskstoragekey.json
kubectl create secret generic app-secrets \
  --from-literal=MONGODB_URI='your-mongodb-uri' \
  --from-literal=GOOGLE_API_KEY='your-google-api-key'

# Deploy
kubectl apply -f k8s/app.yaml

# Expose service
kubectl expose deployment flask-app-tutorial --type=LoadBalancer --port 80 --target-port 8080
kubectl get services -l name=flask-app-tutorial
```

### Cleanup

```
gcloud container clusters delete my-cluster --zone us-central1-a
```
## Inspired by

- [A Guide to Deploy Flask App on Google Kubernetes Engine](https://medium.com/google-cloud/a-guide-to-deploy-flask-app-on-google-kubernetes-engine-bfbbee5c6fb)

