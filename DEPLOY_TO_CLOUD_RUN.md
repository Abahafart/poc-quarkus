# Deploy Docker Image to Google Cloud Run

This guide explains how to deploy your local Docker image to Google Cloud Run.

## Prerequisites

- Google Cloud account with billing enabled
- `gcloud` CLI installed and configured
- Docker installed locally
- Your Docker image built locally

## Step 1: Enable Required APIs

```bash
gcloud services enable run.googleapis.com
gcloud services enable containerregistry.googleapis.com
gcloud services enable artifactregistry.googleapis.com
```

## Step 2: Configure Docker for GCP

Authenticate Docker with Google Cloud:

```bash
gcloud auth configure-docker
```

For Artifact Registry (recommended):
```bash
gcloud auth configure-docker [REGION]-docker.pkg.dev
```

Example:
```bash
gcloud auth configure-docker us-central1-docker.pkg.dev
```

## Step 3: Create Artifact Registry Repository (Recommended)

```bash
gcloud artifacts repositories create [REPOSITORY-NAME] \
    --repository-format=docker \
    --location=[REGION] \
    --description="Docker repository"
```

Example:
```bash
gcloud artifacts repositories create my-repo \
    --repository-format=docker \
    --location=us-central1 \
    --description="Docker repository"
```

## Step 4: Tag Your Local Image for GCP

### For Artifact Registry (Recommended):
```bash
docker tag [LOCAL-IMAGE]:[TAG] [REGION]-docker.pkg.dev/[PROJECT-ID]/[REPOSITORY]/[IMAGE]:[TAG]
```

Example:
```bash
docker tag poc:latest us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest
```

### For Container Registry (GCR):
```bash
docker tag [LOCAL-IMAGE]:[TAG] gcr.io/[PROJECT-ID]/[IMAGE]:[TAG]
```

Example:
```bash
docker tag poc:latest gcr.io/my-project-123456/poc:latest
```

## Step 5: Push Image to GCP Registry

### For Artifact Registry:
```bash
docker push [REGION]-docker.pkg.dev/[PROJECT-ID]/[REPOSITORY]/[IMAGE]:[TAG]
```

Example:
```bash
docker push us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest
```

### For Container Registry:
```bash
docker push gcr.io/[PROJECT-ID]/[IMAGE]:[TAG]
```

Example:
```bash
docker push gcr.io/my-project-123456/poc:latest
```

## Step 6: Deploy to Cloud Run

### Using gcloud CLI:
```bash
gcloud run deploy [SERVICE-NAME] \
    --image [IMAGE-URL] \
    --platform managed \
    --region [REGION] \
    --allow-unauthenticated
```

Example with Artifact Registry:
```bash
gcloud run deploy poc-service \
    --image us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest \
    --platform managed \
    --region us-central1 \
    --allow-unauthenticated
```

Example with GCR:
```bash
gcloud run deploy poc-service \
    --image gcr.io/my-project-123456/poc:latest \
    --platform managed \
    --region us-central1 \
    --allow-unauthenticated
```

### Using GCP Console:

1. Go to **Cloud Run** in GCP Console
2. Click **Create Service**
3. Select **"Deploy one revision from an existing container image"**
4. In the **Container Image URL** field, enter:
   - **Artifact Registry**: `us-central1-docker.pkg.dev/[PROJECT-ID]/[REPOSITORY]/[IMAGE]:latest`
   - **GCR**: `gcr.io/[PROJECT-ID]/[IMAGE]:latest`
5. Enter a **Service Name**
6. Select **Region**
7. Configure **Authentication** (Allow unauthenticated for public access)
8. Click **Create**

## Container Image URL Format Examples

### ✅ CORRECT URLs for Cloud Run:

```
# Artifact Registry (Recommended)
us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest
europe-west1-docker.pkg.dev/my-project-123456/my-repo/poc:v1.0.0

# Container Registry
gcr.io/my-project-123456/poc:latest
us.gcr.io/my-project-123456/poc:latest
eu.gcr.io/my-project-123456/poc:latest
asia.gcr.io/my-project-123456/poc:latest
```

### ❌ INCORRECT URLs (Will NOT work):

```
# Docker Hub URLs - NOT supported directly
https://hub.docker.com/repository/docker/username/image
docker.io/username/image:latest
username/image:latest

# HTTP/HTTPS URLs - NOT supported
https://registry.example.com/image:latest
```

## Quick Reference: Find Your Project ID

```bash
gcloud config get-value project
```

Or list all projects:
```bash
gcloud projects list
```

## Complete Example Workflow

```bash
# 1. Set your project
gcloud config set project my-project-123456

# 2. Enable APIs
gcloud services enable run.googleapis.com artifactregistry.googleapis.com

# 3. Configure Docker
gcloud auth configure-docker us-central1-docker.pkg.dev

# 4. Create Artifact Registry repository
gcloud artifacts repositories create my-repo \
    --repository-format=docker \
    --location=us-central1

# 5. Tag your local image
docker tag poc:latest us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest

# 6. Push to Artifact Registry
docker push us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest

# 7. Deploy to Cloud Run
gcloud run deploy poc-service \
    --image us-central1-docker.pkg.dev/my-project-123456/my-repo/poc:latest \
    --platform managed \
    --region us-central1 \
    --allow-unauthenticated
```

## Troubleshooting

### Error: "Cloud Run Admin API has not been used"
Enable the API:
```bash
gcloud services enable run.googleapis.com
```
Wait a few minutes for the API to propagate.

### Error: "Permission denied"
Ensure you have the required IAM roles:
```bash
gcloud projects add-iam-policy-binding [PROJECT-ID] \
    --member="user:[YOUR-EMAIL]" \
    --role="roles/run.admin"
```

### Error: "Invalid image URL"
- Ensure you're using GCR or Artifact Registry URLs
- Verify the image exists: `gcloud artifacts docker images list [REGION]-docker.pkg.dev/[PROJECT-ID]/[REPOSITORY]`

### Error: "Container failed to start"
- Check your application listens on the PORT environment variable
- Cloud Run sets the PORT variable automatically (usually 8080)
- Update your app to use: `process.env.PORT` or `System.getenv("PORT")`

## Additional Configuration Options

### Set Memory and CPU:
```bash
gcloud run deploy poc-service \
    --image gcr.io/my-project-123456/poc:latest \
    --memory 512Mi \
    --cpu 1 \
    --region us-central1
```

### Set Environment Variables:
```bash
gcloud run deploy poc-service \
    --image gcr.io/my-project-123456/poc:latest \
    --set-env-vars "KEY1=value1,KEY2=value2" \
    --region us-central1
```

### Set Max Instances:
```bash
gcloud run deploy poc-service \
    --image gcr.io/my-project-123456/poc:latest \
    --max-instances 10 \
    --region us-central1
```

## Next Steps

After deployment, you'll receive a URL like:
```
https://poc-service-[hash]-uc.a.run.app
```

You can:
- Access your service at this URL
- Set up custom domains
- Configure CI/CD with GitHub Actions
- Monitor logs in Cloud Logging
