# Deploying JWT Authentication System to GitHub Container Registry

## Overview

This document explains how to containerize and deploy the JWT authentication system to GitHub Container Registry (GHCR), allowing you to host your Docker images on GitHub and run them anywhere.

## Prerequisites

1. GitHub account
2. Docker installed locally
3. GitHub CLI installed (optional but recommended)
4. This JWT authentication system code

## Containerizing the Application

### 1. Dockerfile Preparation

The system already includes Docker configuration files:
- `docker/app/Dockerfile` - For the Node.js application
- `docker/nginx/Dockerfile` - For the NGINX reverse proxy
- `docker-compose.yml` - For orchestrating all services

### 2. Multi-stage Production Dockerfile

Create an optimized production Dockerfile:

```dockerfile
# In docker/app/Dockerfile.prod
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force
COPY . .

# Production stage
FROM node:18-alpine AS production
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

# Copy dependencies and source
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/src ./src
COPY --from=builder /app/package*.json ./

# Set proper ownership
RUN chown -R nextjs:nodejs /app
USER nextjs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

# Start application
CMD ["node", "src/server.js"]
```

## GitHub Container Registry Setup

### 1. GitHub Repository Preparation

1. Create a new repository on GitHub for your authentication system
2. Push your code to the repository:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/auth-system.git
git push -u origin main
```

### 2. GitHub Personal Access Token

1. Go to GitHub Settings > Developer settings > Personal access tokens
2. Generate a new token with `read:packages` and `write:packages` scopes
3. Save the token securely

### 3. Docker Login to GHCR

```bash
echo $CR_PAT | docker login ghcr.io -u USERNAME --password-stdin
```

Replace `USERNAME` with your GitHub username and `CR_PAT` with your personal access token.

## Building and Pushing Images

### 1. Build the Application Image

```bash
# Build the application image
docker build -t ghcr.io/yourusername/auth-system-app:latest -f docker/app/Dockerfile.prod .

# Tag with version if needed
docker tag ghcr.io/yourusername/auth-system-app:latest ghcr.io/yourusername/auth-system-app:v1.0.0
```

### 2. Build the NGINX Image

```bash
# Build the NGINX image
docker build -t ghcr.io/yourusername/auth-system-nginx:latest -f docker/nginx/Dockerfile docker/nginx

# Tag with version if needed
docker tag ghcr.io/yourusername/auth-system-nginx:latest ghcr.io/yourusername/auth-system-nginx:v1.0.0
```

### 3. Push Images to GHCR

```bash
# Push application image
docker push ghcr.io/yourusername/auth-system-app:latest
docker push ghcr.io/yourusername/auth-system-app:v1.0.0

# Push NGINX image
docker push ghcr.io/yourusername/auth-system-nginx:latest
docker push ghcr.io/yourusername/auth-system-nginx:v1.0.0
```

## GitHub Actions for CI/CD

### 1. Workflow Configuration

Create `.github/workflows/docker-publish.yml`:

```yaml
name: Docker

on:
  push:
    branches: [ main ]
    # Publish semver tags as releases.
    tags: [ 'v*.*.*' ]
  pull_request:
    branches: [ main ]

env:
  # Use docker.io for Docker Hub if empty
  REGISTRY: ghcr.io
  # github.repository as <account>/<repo>
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      # This is used to complete the identity challenge
      # with sigstore/fulcio when running outside of PRs.
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      # Install the cosign tool except on PR
      # https://github.com/sigstore/cosign-installer
      - name: Install cosign
        if: github.event_name != 'pull_request'
        uses: sigstore/cosign-installer@v3.1.0
        with:
          cosign-release: 'v3.1.0'

      # Workaround: https://github.com/docker/build-push-action/issues/461
      - name: Setup Docker buildx
        uses: docker/setup-buildx-action@79abd3f86f37b796558450bcb5f3010654886979

      # Login against a Docker registry except on PR
      # https://github.com/docker/login-action
      - name: Log into registry ${{ env.REGISTRY }}
        if: github.event_name != 'pull_request'
        uses: docker/login-action@28218f9b04b4f3f62068d7b6ce6ca5b26e35336c
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Extract metadata (tags, labels) for Docker
      # https://github.com/docker/metadata-action
      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@98669ae8f5b559e9f1c58c122bed0b1845b5d507
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      # Build and push Docker image with Buildx (don't push on PR)
      # https://github.com/docker/build-push-action
      - name: Build and push Docker image
        id: build-and-push
        uses: docker/build-push-action@ac9327eae2b366085ac7ded6c02264174fbfa02d
        with:
          context: .
          file: docker/app/Dockerfile.prod
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      # Sign the resulting Docker image digest except on PRs.
      # This will only write to the public Rekor transparency log when the Docker
      # repository is public to avoid leaking data.  If you would like to publish
      # transparency data even for private images, pass --force to cosign below.
      # https://github.com/sigstore/cosign
      - name: Sign the published Docker image
        if: ${{ github.event_name != 'pull_request' }}
        env:
          COSIGN_EXPERIMENTAL: "true"
        # This step uses the identity token to provision an ephemeral certificate
        # against the sigstore community Fulcio instance.
        run: echo "${{ steps.meta.outputs.tags }}" | xargs -I {} cosign sign {}@${{ steps.build-and-push.outputs.digest }}
```

### 2. Repository Secrets

Set up secrets in your GitHub repository:
1. Go to Repository Settings > Secrets and variables > Actions
2. Add the following secrets:
   - `GHCR_USERNAME` - Your GitHub username
   - `GHCR_TOKEN` - Your GitHub personal access token

## Running the Containerized Application

### 1. Pull Images from GHCR

```bash
# Pull the images
docker pull ghcr.io/yourusername/auth-system-app:latest
docker pull ghcr.io/yourusername/auth-system-nginx:latest
```

### 2. Update Docker Compose for GHCR

Modify `docker-compose.yml` to use GHCR images:

```yaml
version: '3.8'

services:
  nginx:
    image: ghcr.io/yourusername/auth-system-nginx:latest
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - app
    volumes:
      - ./docker/nginx/nginx.conf:/etc/nginx/nginx.conf
    networks:
      - app-network
    restart: unless-stopped

  app:
    image: ghcr.io/yourusername/auth-system-app:latest
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=db
      - DB_PORT=5432
      - DB_NAME=authdb
      - DB_USER=postgres
      - DB_PASSWORD=postgres
      - JWT_SECRET=your-super-secret-jwt-key-change-in-production
      - JWT_EXPIRES_IN=900000
      - JWT_REFRESH_EXPIRES_IN=604800000
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - db
      - redis
    networks:
      - app-network
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=authdb
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - app-network
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

### 3. Run the Application

```bash
# Run with docker-compose
docker-compose up -d

# Check the status
docker-compose ps

# View logs
docker-compose logs
```

## Security Considerations for GHCR

### 1. Image Scanning

Enable GitHub's built-in security features:
1. Go to your repository > Security > Code scanning alerts
2. Enable automated scanning for vulnerabilities

### 2. Dependency Management

Keep dependencies updated:
```bash
# Check for outdated dependencies
npm outdated

# Update dependencies
npm update
```

### 3. Image Signing

Use cosign for image signing (included in the GitHub Actions workflow above).

## Access Control

### 1. Package Visibility

Control who can access your images:
1. Go to your GitHub profile > Packages
2. Select your package
3. Click "Package settings"
4. Set visibility (public, private, or internal)

### 2. Access Tokens

Use fine-grained access tokens for different purposes:
1. Read-only tokens for public access
2. Read-write tokens for deployment pipelines

## Monitoring and Maintenance

### 1. Image Versioning

Use semantic versioning:
- `v1.0.0` - Major version
- `v1.0.1` - Minor updates
- `latest` - Always points to the most recent version

### 2. Cleanup Policy

Set up image retention policies:
1. Go to your package settings
2. Configure retention policies to remove old images

### 3. Health Monitoring

Implement health checks in your Docker images (already included in the Dockerfiles).

## Deployment Options

### 1. Self-hosted Deployment

Run on your own servers:
```bash
docker-compose up -d
```

### 2. Cloud Platforms

Deploy to cloud services that support Docker:
- AWS ECS
- Google Cloud Run
- Azure Container Instances
- DigitalOcean Apps

### 3. Kubernetes

For orchestration at scale:
```bash
# Convert docker-compose to Kubernetes manifests
kompose convert

# Apply to cluster
kubectl apply -f .
```

## Troubleshooting

### 1. Authentication Issues

If you can't push to GHCR:
```bash
# Re-authenticate
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin
```

### 2. Image Not Found

Check image tags:
```bash
# List local images
docker images | grep auth-system

# Pull specific tag
docker pull ghcr.io/yourusername/auth-system-app:v1.0.0
```

### 3. Permission Errors

Ensure your GitHub token has the correct scopes:
- `read:packages`
- `write:packages`
- `delete:packages` (if you need to delete images)

This deployment approach allows you to host your JWT authentication system on GitHub Container Registry and run it anywhere that supports Docker containers.