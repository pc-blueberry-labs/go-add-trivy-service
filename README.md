# Go Add Trivy Service

Go service for testing Tekton Pipeline Manager's ability to add Trivy security scanning to existing pipelines.

## Overview

This is a simple HTTP service written in Go using the Gorilla Mux router. It demonstrates a working Tekton pipeline that the agent will modify to add Trivy security scanning.

## Features

- **HTTP Server**: Serves API endpoints
- **Health Check**: `/health` endpoint for readiness probes
- **Info Endpoint**: `/api/info` for service metadata
- **Tekton Pipeline**: Complete CI/CD pipeline with BuildKit

## Endpoints

- `GET /` - Welcome message
- `GET /health` - Health status
- `GET /api/info` - Service information

## Local Development

```bash
# Install dependencies
go mod download

# Run locally
go run main.go

# Build binary
go build -o server .

# Run binary
./server
```

The service will start on port `8080` by default. Set `PORT` environment variable to use a different port.

## Docker

```bash
# Build image
docker build -t go-add-trivy-service:latest .

# Run container
docker run -p 8080:8080 go-add-trivy-service:latest
```

## Pipeline

The `.planton/pipeline.yaml` file contains a complete Tekton pipeline with:
- **git-checkout**: Clones the repository
- **build-image**: Builds container image using BuildKit
- **kustomize-build**: Generates Kubernetes manifests

## Test Case

This repository is part of TC-015 (Add Security Scan to Go Pipeline) for the Tekton Pipeline Manager agent test suite. The test validates that the agent can:
1. Analyze the existing pipeline
2. Add a Trivy security scan task after the buildkit task
3. Configure it to scan the built container image
4. Create a PR with the changes

## License

MIT
