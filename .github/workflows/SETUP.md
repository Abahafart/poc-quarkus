# GitHub Actions Cloud Run Deployment Setup

This guide will help you set up the necessary GCP resources and GitHub secrets to deploy your Quarkus native application to Google Cloud Run.

## Prerequisites

- Google Cloud Platform account
- gcloud CLI installed locally
- GitHub repository with admin access

## GCP Setup

### 1. Set Environment Variables

```bash
export PROJECT_ID="your-gcp-project-id"
export SERVICE_ACCOUNT_NAME="github-actions-deployer"
export WORKLOAD_IDENTITY_POOL="github-actions-pool"
export WORKLOAD_IDENTITY_PROVIDER="github-actions-provider"
export GITHUB_REPO="your-github-username/your-repo-name"
```

### 2. Enable Required APIs

```bash
gcloud services enable \
  run.googleapis.com \
  containerregistry.googleapis.com \
  cloudbuild.googleapis.com \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  --project=$PROJECT_ID
```

### 3. Create Service Account

```bash
gcloud iam service-accounts create $SERVICE_ACCOUNT_NAME \
  --display-name="GitHub Actions Deployer" \
  --project=$PROJECT_ID
```

### 4. Grant Required Permissions

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/run.admin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/storage.admin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountUser"
```

### 5. Set Up Workload Identity Federation

```bash
# Create Workload Identity Pool
gcloud iam workload-identity-pools create $WORKLOAD_IDENTITY_POOL \
  --location="global" \
  --display-name="GitHub Actions Pool" \
  --project=$PROJECT_ID

# Create Workload Identity Provider
gcloud iam workload-identity-pools providers create-oidc $WORKLOAD_IDENTITY_PROVIDER \
  --location="global" \
  --workload-identity-pool=$WORKLOAD_IDENTITY_POOL \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository" \
  --project=$PROJECT_ID

# Allow GitHub Actions to impersonate the service account
gcloud iam service-accounts add-iam-policy-binding \
  "${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')/locations/global/workloadIdentityPools/${WORKLOAD_IDENTITY_POOL}/attribute.repository/${GITHUB_REPO}" \
  --project=$PROJECT_ID
```

### 6. Get Workload Identity Provider Resource Name

```bash
gcloud iam workload-identity-pools providers describe $WORKLOAD_IDENTITY_PROVIDER \
  --location="global" \
  --workload-identity-pool=$WORKLOAD_IDENTITY_POOL \
  --format="value(name)" \
  --project=$PROJECT_ID
```

Copy the output - you'll need this for GitHub secrets.

## GitHub Secrets Configuration

Go to your GitHub repository → Settings → Secrets and variables → Actions → New repository secret

Add the following secrets:

### Required Secrets

1. **GCP_PROJECT_ID**
   - Value: Your GCP project ID (e.g., `my-project-123456`)

2. **GCP_WORKLOAD_IDENTITY_PROVIDER**
   - Value: The full resource name from step 6 above
   - Format: `projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/POOL_NAME/providers/PROVIDER_NAME`

3. **GCP_SERVICE_ACCOUNT**
   - Value: `github-actions-deployer@YOUR_PROJECT_ID.iam.gserviceaccount.com`

## Workflow Configuration

The workflow is configured in `.github/workflows/deploy-cloudrun.yml` with the following defaults:

- **Service Name**: `poc-github-actions`
- **Region**: `us-central1`
- **Memory**: 512Mi
- **CPU**: 1
- **Min Instances**: 0 (scales to zero)
- **Max Instances**: 10

### Customization

You can modify these values in the workflow file:

```yaml
env:
  SERVICE_NAME: your-service-name  # Change service name
  REGION: us-east1                 # Change region
```

Or in the deploy step:

```yaml
--memory 1Gi                       # Increase memory
--cpu 2                            # Increase CPU
--min-instances 1                  # Keep warm instance
```

## Testing the Deployment

1. Push to the `main` branch or manually trigger the workflow
2. Monitor the workflow in GitHub Actions tab
3. Once deployed, the workflow will output the Cloud Run service URL
4. Test your endpoints:
   ```bash
   curl https://your-service-url.run.app/q/health/ready
   ```

## Troubleshooting

### Build Fails
- Check GraalVM compatibility with your dependencies
- Review native build logs for reflection/resource issues

### Authentication Fails
- Verify Workload Identity Federation setup
- Check service account permissions
- Ensure GitHub repository name matches exactly

### Deployment Fails
- Verify Cloud Run API is enabled
- Check service account has `roles/run.admin`
- Review Cloud Run logs in GCP Console

### Service Doesn't Start
- Check container logs in Cloud Run console
- Verify port 8080 is exposed correctly
- Ensure health check endpoint is accessible

## Additional Resources

- [Quarkus Native Guide](https://quarkus.io/guides/building-native-image)
- [Cloud Run Documentation](https://cloud.google.com/run/docs)
- [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
