# Docker Setup for EduGoes LTI Platform

This guide explains how to run the EduGoes LTI platform using Docker.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2.0+

## Quick Start

### 1. Generate RSA Keys

```bash
# Generate private key
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out platform_rsa.pem

# Convert to base64
base64 -w0 platform_rsa.pem > platform_rsa.pem.b64

# Generate key ID
uuidgen
```

### 2. Configure Environment

```bash
# Copy example environment file
cp .env.example .env

# Edit .env with your values
# - PLATFORM_PRIVATE_KEY_B64: content of platform_rsa.pem.b64
# - PLATFORM_KID: output of uuidgen
# - PUBLIC_BASE_URL: your domain (e.g., https://your-domain.ngrok-free.app)
# - ENCRYPTION_KEY: random 32+ character string
# - LTI_KEY: random 32+ character string
```

### 3. Build and Run

```bash
# Build all services
docker compose build

# Start all services
docker compose up -d

# View logs
docker compose logs -f
```

### 4. Access the Application

- **Frontend**: http://localhost
- **Backend API**: http://localhost/api
- **LTI Tool**: http://localhost/tool
- **JWKS**: http://localhost/.well-known/jwks.json

## Services

| Service   | Internal Port | Description                    |
|-----------|---------------|--------------------------------|
| backend   | 8080          | Go LTI Platform API            |
| frontend  | 80            | Vite React Frontend            |
| ltijs     | 4000          | Node.js LTI Tool               |
| mongodb   | 27017         | MongoDB for ltijs              |
| nginx     | 80            | Reverse proxy (exposed)        |

## Development Mode

For development with hot-reload, use the development compose file:

```bash
docker compose -f docker-compose.dev.yml up
```

## Useful Commands

```bash
# Stop all services
docker compose down

# Stop and remove volumes (clean slate)
docker compose down -v

# Rebuild a specific service
docker compose build backend

# View logs for a specific service
docker compose logs -f backend

# Execute command in container
docker compose exec backend sh
```

## Ngrok Integration (External LTI Tools)

To integrate with external LTI tools (H5P, Moodle, etc.), you need a public URL. Ngrok is included as an optional Docker service.

### 1. Get Ngrok Credentials

1. Sign up at [ngrok.com](https://dashboard.ngrok.com/signup)
2. Get your auth token from [dashboard](https://dashboard.ngrok.com/get-started/your-authtoken)
3. Get your free static domain from [domains](https://dashboard.ngrok.com/cloud-edge/domains)

### 2. Configure `.env`

```bash
# Add your ngrok credentials
NGROK_AUTHTOKEN=your-ngrok-auth-token
NGROK_URL=your-subdomain.ngrok-free.app

# Update URLs to use ngrok domain
PUBLIC_BASE_URL=https://your-subdomain.ngrok-free.app
TOOL_URL=https://your-subdomain.ngrok-free.app/tool
```

### 3. Start with Ngrok

```bash
# Start all services including ngrok
docker compose --profile ngrok up -d

# View ngrok logs
docker compose logs -f ngrok
```

### 4. Access

- **Public URL**: https://your-subdomain.ngrok-free.app
- **Ngrok Dashboard**: http://localhost:4040 (inspect traffic)

### Traffic Flow

```
External LTI Tool
       ↓
https://your-subdomain.ngrok-free.app (ngrok)
       ↓
nginx:80 (Docker internal)
       ↓
  ┌────┴────┬─────────┐
  ↓         ↓         ↓
frontend  backend   ltijs
```

## Production Deployment

For production with a real domain (without ngrok):

1. Update `PUBLIC_BASE_URL` in `.env` to your public URL
2. Update `TOOL_URL` to `https://your-domain/tool`
3. Configure your reverse proxy/load balancer to forward to port 80
4. Add SSL termination at your reverse proxy

## Troubleshooting

### MongoDB connection issues
```bash
# Check if MongoDB is healthy
docker compose ps mongodb

# View MongoDB logs
docker compose logs mongodb
```

### Backend not starting
```bash
# Check environment variables
docker compose config

# View backend logs
docker compose logs backend
```

### Frontend build issues
```bash
# Rebuild frontend
docker compose build --no-cache frontend
```
