# Kubernetes Python App with Helm and AWS Pipeline

This project demonstrates deploying a **Python Flask application** to **Amazon EKS** using **Helm** and an AWS **CodePipeline/CodeBuild** pipeline.

## 📂 Project Structure
```
python-app/
├── app.py              # Sample Flask app
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker image build file
├── buildspec.yaml      # AWS CodeBuild spec for build & deploy
└── helm-chart/         # Helm chart for Kubernetes deployment
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml
```

## 🚀 Deployment Steps

### 1. Create ECR Repository
```bash
aws ecr create-repository --repository-name my-python-app --region us-east-1
```

### 2. Setup CodePipeline/CodeBuild
- Set environment variables in CodeBuild:
  - `AWS_ACCOUNT_ID`
  - `AWS_REGION`
  - `EKS_CLUSTER_NAME`
  - `ECR_REPOSITORY` (e.g., `my-python-app`)
  - `APP_NAME` (Helm release name, e.g., `myapp`)
  - `APP_NAMESPACE` (Kubernetes namespace, e.g., `default`)

### 3. Pipeline Flow
1. CodeBuild installs dependencies.  
2. Builds Docker image for the Python app.  
3. Pushes image to **Amazon ECR**.  
4. Deploys/updates application on **EKS** using Helm.

### 4. Deploy Manually with Helm (optional)
```bash
helm upgrade --install myapp ./helm-chart   --namespace default   --set image.repository=<AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/my-python-app   --set image.tag=latest
```

### 5. Access Application
- If using `service.type: LoadBalancer`, get the external IP:
```bash
kubectl get svc -n default
```

- Open in browser: `http://<EXTERNAL-IP>:5000`

## ✅ Tech Stack
- Python (Flask)
- Docker
- Amazon ECR (container registry)
- Amazon EKS (Kubernetes)
- Helm (package manager)
- AWS CodePipeline + CodeBuild (CI/CD)

---
Happy deploying 🚀
