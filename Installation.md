
# Installation Guide

## System Requirements

### Supported Platforms
- **Linux** (Ubuntu, Debian, CentOS, Fedora, etc.)
- **WSL1/WSL2** (Windows Subsystem for Linux)
- **Termux** (Android)
- **Docker** (All platforms)

### Minimum Requirements
- **RAM**: 2GB (4GB recommended)
- **Storage**: 1GB free space
- **CPU**: 2 cores (4+ recommended for large scans)

### Dependencies
- Rust 1.70+
- C compiler (gcc/clang)
- OpenSSL development libraries
- SQLite development libraries

## Quick Installation

### Automated Setup (Recommended)

```bash
# Clone the repository
git clone https://github.com/FJ-cyberzilla/Port-ZiLLA.git
cd Port-ZiLLA

# Run the advanced setup script
./scripts/setup.sh
```

The setup script will:

· Detect your platform automatically
· Install missing dependencies
· Configure network settings
· Build the application
· Initialize the database

Manual Installation

1. Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

2. Install System Dependencies

Ubuntu/Debian:

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libssl-dev libsqlite3-dev
```

CentOS/RHEL/Fedora:

```bash
sudo yum groupinstall -y "Development Tools"
sudo yum install -y pkgconfig openssl-devel sqlite-devel
# Or for newer versions:
# sudo dnf install @development-tools pkgconfig openssl-devel sqlite-devel
```

Termux:

```bash
pkg update
pkg install rust build-essential openssl-tool sqlite
3. Build Port-ZiLLA

```bash
# Clone repository
git clone https://github.com/FJ-cyberzilla/Port-ZiLLA.git
cd Port-ZiLLA

# Build in release mode
cargo build --release

# The binary will be at: ./target/release/portzilla
```

Docker Installation

Using Docker Compose (Recommended)

```bash
# Clone repository
git clone https://github.com/FJ-cyberzilla/Port-ZiLLA.git
cd Port-ZiLLA

# Start with Docker Compose
docker-compose up -d

# Check logs
docker-compose logs -f
```

Manual Docker Build

```bash
# Build the image
docker build -t portzilla .

# Run the container
docker run -it -p 8080:8080 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/exports:/app/exports \
  -v $(pwd)/logs:/app/logs \
  portzilla
```

Docker Volume Persistence

To persist data across container restarts, mount these volumes:

· /app/data - Database and application data
· /app/exports - Scan results and exports
· /app/logs - Application logs
· /app/config - Custom configuration files

Platform-Specific Notes

WSL1/WSL2

· Ensure Windows Defender allows network traffic
· Use --stealth-mode for better results
· Consider increasing timeout values

Termux (Android)

· Grant storage permissions: termux-setup-storage
· Some network features may be limited
· Use --max-threads 50 for better performance

Enterprise Linux (RHEL/CentOS)

· May require EPEL repository for some packages
· SELinux might require additional configuration
· Consider using Podman instead of Docker

Verification

After installation, verify everything works:

```bash
# Check version
./target/release/portzilla --version

# Test basic functionality
./target/release/portzilla --help

# Run health check (if using Docker)
docker-compose exec portzilla portzilla health-check
```

Next Steps

· [[Configuration]] - Configure Port-ZiLLA for your environment
· [[Quick Start]] - Run your first scan
· [[Docker Deployment]] - Production deployment guide

```

## **Docker-Deployment.md**

```markdown
# Docker Deployment Guide

## Overview

Port-ZiLLA is fully containerized and can be deployed using Docker for easy, consistent deployments across different environments.

## Quick Start

### Using Docker Compose (Recommended)

```bash
# Clone the repository
git clone https://github.com/FJ-cyberzilla/Port-ZiLLA.git
cd Port-ZiLLA

# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f portzilla
```

Manual Docker Run

```bash
# Build the image
docker build -t portzilla .

# Run the container
docker run -d \
  --name portzilla \
  -p 8080:8080 \
  -v portzilla_data:/app/data \
  -v portzilla_exports:/app/exports \
  -v portzilla_logs:/app/logs \
  portzilla
```

Docker Compose Configuration

Basic docker-compose.yml

```yaml
version: '3.8'

services:
  portzilla:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - portzilla_data:/app/data
      - portzilla_exports:/app/exports  
      - portzilla_logs:/app/logs
      - ./config:/app/config:ro
    environment:
      - RUST_LOG=info
      - DATABASE_URL=sqlite:/app/data/portzilla.db
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "portzilla", "health-check"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  portzilla_data:
  portzilla_exports:
  portzilla_logs:
```

Production docker-compose.yml

```yaml
version: '3.8'

services:
  portzilla:
    image: your-registry/portzilla:latest
    ports:
      - "8080:8080"
    volumes:
      - /mnt/portzilla/data:/app/data
      - /mnt/portzilla/exports:/app/exports
      - /mnt/portzilla/logs:/app/logs
      - /etc/portzilla/config:/app/config:ro
    environment:
      - RUST_LOG=info
      - DATABASE_URL=sqlite:/app/data/portzilla.db
      - API_ENABLED=true
      - API_AUTH_ENABLED=true
      - API_DEFAULT_KEY=your-secure-api-key
    restart: always
    healthcheck:
      test: ["CMD", "portzilla", "health-check"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '2.0'
        reservations:
          memory: 1G
          cpus: '1.0'
```

Environment Variables

Variable Default Description
DATABASE_URL sqlite:portzilla.db Database connection string
RUST_LOG info Logging level
API_ENABLED false Enable REST API
API_BIND_ADDRESS 127.0.0.1:8080 API bind address
API_AUTH_ENABLED true Enable API authentication
SCANNER_MAX_THREADS 200 Maximum scanning threads

Volume Mounts

Essential Volumes

· /app/data - Database and application state
· /app/exports - Scan results and reports
· /app/logs - Application logs

Optional Volumes

· /app/config - Custom configuration files
· /app/backups - Database backups

Security Considerations

Non-Root User

The container runs as a non-root user (portzilla with UID 1000) for security.

Network Security

```yaml
# Restrict network exposure
ports:
  - "127.0.0.1:8080:8080"  # Localhost only
```

Resource Limits

```yaml
deploy:
  resources:
    limits:
      memory: 2G
      cpus: '2.0'
```

Health Checks

The container includes a health check that verifies:

· Database connectivity
· Application responsiveness
· API endpoint availability (if enabled)

Monitoring

Logs

```bash
# View logs
docker-compose logs portzilla

# Follow logs
docker-compose logs -f portzilla

# Check specific service
docker-compose logs portzilla --tail=100
```

Metrics

```bash
# Container stats
docker stats portzilla

# Resource usage
docker-compose top portzilla
```

Backup and Recovery

Database Backups

```bash
# Backup database
docker-compose exec portzilla cp /app/data/portzilla.db /app/backups/portzilla-$(date +%Y%m%d).db

# Restore database
docker-compose exec portzilla cp /app/backups/portzilla-backup.db /app/data/portzilla.db
```

Volume Backups

```bash
# Backup all data
docker run --rm -v portzilla_data:/source -v $(pwd)/backups:/backup alpine \
  tar czf /backup/portzilla-data-$(date +%Y%m%d).tar.gz -C /source ./
```

Troubleshooting

Common Issues

Container won't start:

```bash
# Check logs
docker-compose logs portzilla

# Check disk space
docker system df
```

Health check failures:

```bash
# Manual health check
docker-compose exec portzilla portzilla health-check

# Check database
docker-compose exec portzilla ls -la /app/data/
```

Performance issues:

```yaml
# Increase resources
deploy:
  resources:
    limits:
      memory: 4G
      cpus: '4.0'
```

Production Deployment

Using a Registry

```bash
# Build and push
docker build -t your-registry/portzilla:latest .
docker push your-registry/portzilla:latest

# Deploy
docker-compose pull
docker-compose up -d
```

Orchestration

For Kubernetes or other orchestrators, see the [[Production Setup]] guide.

Next Steps

· [[Production Setup]] - Enterprise deployment guide
· [[Configuration]] - Application configuration
· [[API Reference]] - REST API documentation

```

## **Usage-Examples.md**

```markdown
# Usage Examples

## Interactive Mode

The easiest way to use Port-ZiLLA is through the interactive mode:

```bash
portzilla interactive
```

This launches a user-friendly terminal interface with menus and guided options.

Basic Scanning

Quick Scan (Top 100 Ports)

```bash
portzilla scan 192.168.1.1 --scan-type quick
```

Standard Scan (Top 1000 Ports)

```bash
portzilla scan example.com --scan-type standard
```

Full Scan (All Ports)

```bash
portzilla scan 10.0.0.1 --scan-type full
```

Custom Port Range

```bash
portzilla scan 192.168.1.1 --port-range 1-1000
portzilla scan 192.168.1.1 --port-range 80,443,22,21,25
```

Advanced Scanning

With Specific Thread Count

```bash
portzilla scan 192.168.1.1 --scan-type standard --threads 100
```

Custom Timeout

```bash
portzilla scan 192.168.1.1 --timeout 500  # 500ms timeout
```

Stealth Mode (SYN Scanning)

```bash
sudo portzilla scan 192.168.1.1 --stealth-mode
```

Note: Stealth mode requires root privileges

UDP Scanning

```bash
portzilla scan 192.168.1.1 --udp-scan --port-range 53,161,123
```

Vulnerability Assessment

Scan with Vulnerability Detection

```bash
portzilla scan 192.168.1.1 --vulnerability-scan
```

Vulnerability Scan Only (on existing results)

```bash
portzilla vulnerability --scan-id SCAN_ID_HERE
```

Update Vulnerability Database

```bash
portzilla vulnerability --update-db
```

Output and Export

Save Results to File

```bash
portzilla scan 192.168.1.1 --scan-type quick --output scan-results.json
```

Export in Different Formats

```bash
portzilla export SCAN_ID_HERE --format json
portzilla export SCAN_ID_HERE --format csv
portzilla export SCAN_ID_HERE --format html
portzilla export SCAN_ID_HERE --format pdf
```

Auto-export after scan

```bash
portzilla scan 192.168.1.1 --auto-export --export-format html
```

API Usage

Start API Server

```bash
portzilla server --bind 0.0.0.0:8080 --api-key your-secure-key
```

Using the API

Start a Scan

```bash
curl -X POST http://localhost:8080/api/v1/scans \
  -H "X-API-Key: your-secure-key" \
  -H "Content-Type: application/json" \
  -d '{
    "target": "192.168.1.1",
    "scan_type": "quick"
  }'
```

Get Scan Results

```bash
curl -H "X-API-Key: your-secure-key" \
  http://localhost:8080/api/v1/scans/SCAN_ID_HERE
```

List All Scans

```bash
curl -H "X-API-Key: your-secure-key" \
  http://localhost:8080/api/v1/scans
```

Configuration Examples

Scan Your Local Network

```bash
portzilla scan 192.168.1.0/24 --scan-type quick --threads 50
```

Comprehensive Security Assessment

```bash
portzilla scan example.com \
  --scan-type full \
  --vulnerability-scan \
  --enable-service-detection \
  --enable-banner-grabbing \
  --output comprehensive-report.html
```

Scheduled Scanning with Cron

```bash
# Add to crontab (crontab -e)
0 2 * * * /path/to/portzilla scan 192.168.1.1 --scan-type quick --auto-export
```

Docker Examples

Run Interactive Mode in Docker

```bash
docker run -it portzilla interactive
```

Scan from Docker Container

```bash
docker run -it portzilla scan 192.168.1.1 --scan-type quick
```

Persistent Docker Deployment

```bash
docker run -d \
  --name portzilla \
  -p 8080:8080 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/exports:/app/exports \
  portzilla server --bind 0.0.0.0:8080
```

Real-World Scenarios

Network Inventory

```bash
# Scan entire subnet for common services
portzilla scan 192.168.1.0/24 --port-range 22,80,443,3389,5900 --threads 100
```

Web Server Assessment

```bash
portzilla scan webserver.example.com \
  --port-range 80,443,8080,8443 \
  --enable-banner-grabbing \
  --vulnerability-scan
```

Database Server Check

```bash
portzilla scan dbserver.example.com \
  --port-range 1433,3306,5432,27017,6379 \
  --enable-service-detection
```

Quick Security Audit

```bash
portzilla scan target.example.com \
  --scan-type standard \
  --vulnerability-scan \
  --auto-export \
  --export-format html
```

Performance Tips

For Large Networks

```bash
portzilla scan 10.0.0.0/16 --scan-type quick --threads 500 --timeout 200
```

For Slow Networks

```bash
portzilla scan remote-host.com --timeout 2000 --threads 50
```

Memory-Constrained Environments

```bash
portzilla scan target --threads 50 --chunk-size 50
```

Output Examples

Scan Results

```
╔══════════════════════════════════════════════════════════╗
║                      SCAN COMPLETE                     ║
╚══════════════════════════════════════════════════════════╝

✅ Open Ports Found: 3
⏱️  Duration: 12.34 seconds

PORT    SERVICE    STATUS    BANNER
22      SSH        OPEN      OpenSSH 8.2p1
80      HTTP       OPEN      nginx/1.18.0
443     HTTPS      OPEN      nginx/1.18.0
```

Vulnerability Report

```
🔍 VULNERABILITY ASSESSMENT
===========================

⚠️  Critical: 1   🔴 High: 2   🟡 Medium: 3   🔵 Low: 5

[CRITICAL] Port 22 - SSH
• CVE-2024-6387: RegreSSHion vulnerability
• Mitigation: Update OpenSSH to latest version

[HIGH] Port 80 - HTTP
• Outdated nginx version
• Mitigation: Update to nginx 1.24+
```

Next Steps

· [[Command Reference]] - Complete command documentation
· [[Configuration]] - Advanced configuration options
· [[API Reference]] - REST API documentation
