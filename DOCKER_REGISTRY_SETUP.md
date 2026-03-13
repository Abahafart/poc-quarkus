# Docker Registry Setup Guide

This guide explains how to push your local Docker image to a Docker registry (Docker Hub or private registry).

## Prerequisites

- Docker installed on your local machine
- A Docker registry account (Docker Hub, Google Container Registry, etc.)
- Your Docker image built locally

## Steps to Push Local Docker Image to Registry

### 1. Login to Docker Registry

For **Docker Hub**:
```bash
docker login
```
Enter your Docker Hub username and password when prompted.

For **Private Registry** (e.g., Google Container Registry):
```bash
docker login [REGISTRY_URL]
# Example for GCR:
# docker login gcr.io
```

### 2. List Your Local Docker Images

Check your available local images:
```bash
docker images
```

### 3. Tag Your Docker Image

Tag your local image with the registry path:

For **Docker Hub**:
```bash
docker tag [LOCAL_IMAGE_NAME]:[TAG] [DOCKER_USERNAME]/[REPOSITORY_NAME]:[TAG]
```

Example:
```bash
docker tag myapp:latest johndoe/myapp:latest
```

For **Private Registry** (e.g., GCR):
```bash
docker tag [LOCAL_IMAGE_NAME]:[TAG] [REGISTRY_URL]/[PROJECT_ID]/[IMAGE_NAME]:[TAG]
```

Example:
```bash
docker tag myapp:latest gcr.io/my-project/myapp:latest
```

### 4. Push the Image to Registry

For **Docker Hub**:
```bash
docker push [DOCKER_USERNAME]/[REPOSITORY_NAME]:[TAG]
```

Example:
```bash
docker push johndoe/myapp:latest
```

For **Private Registry**:
```bash
docker push [REGISTRY_URL]/[PROJECT_ID]/[IMAGE_NAME]:[TAG]
```

Example:
```bash
docker push gcr.io/my-project/myapp:latest
```

### 5. Verify the Push

Check your registry dashboard to confirm the image was pushed successfully:
- **Docker Hub**: https://hub.docker.com/
- **GCR**: Google Cloud Console > Container Registry

## Quick Reference Commands

```bash
# Login
docker login

# Tag image
docker tag myapp:latest username/myapp:latest

# Push image
docker push username/myapp:latest

# Pull image (to verify)
docker pull username/myapp:latest
```

## Common Issues and Solutions

### Authentication Failed
- Ensure you're logged in: `docker login`
- Verify your credentials are correct
- Check if you have permission to push to the repository

### Image Not Found
- Verify the image exists locally: `docker images`
- Check the image name and tag are correct

### Permission Denied
- Ensure you have write access to the repository
- For private registries, verify your service account has the correct IAM roles

## Additional Tips

- **Use specific tags**: Instead of `latest`, use version numbers (e.g., `v1.0.0`)
- **Multi-architecture builds**: Use `docker buildx` for multi-platform images
- **Automate with CI/CD**: Integrate with GitHub Actions for automatic pushes

## Example Workflow

```bash
# 1. Build your image
docker build -t myapp:1.0.0 .

# 2. Login to registry
docker login

# 3. Tag for registry
docker tag myapp:1.0.0 username/myapp:1.0.0
docker tag myapp:1.0.0 username/myapp:latest

# 4. Push both tags
docker push username/myapp:1.0.0
docker push username/myapp:latest
```

## Next Steps

After pushing your image to the registry, you can:
- Pull the image on any machine with `docker pull`
- Use it in Kubernetes deployments
- Reference it in Docker Compose files
- Deploy to cloud platforms (Cloud Run, ECS, etc.)
