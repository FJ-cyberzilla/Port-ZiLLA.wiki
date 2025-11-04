## **Troubleshooting.md**

```markdown
# Troubleshooting Guide

## Common Issues and Solutions

### Build Issues

#### "Rust not found"
**Problem:** Rust compiler is not installed or not in PATH.

**Solution:**
```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

"Missing dependencies"

Problem: Build fails due to missing system libraries.

Solution:
Ubuntu/Debian:

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libssl-dev libsqlite3-dev
```

CentOS/RHEL:

```bash
sudo yum groupinstall -y "Development Tools"
sudo yum install -y pkgconfig openssl-devel sqlite-devel
```

"Linker error"

Problem: C compiler or linker not found.

Solution:

```bash
# Install C compiler
sudo apt install -y gcc  # Ubuntu/Debian
sudo yum install -y gcc  # CentOS/RHEL
```

Runtime Issues

"Permission denied" for network operations

Problem: Regular users can't create raw sockets for stealth scanning.

Solution:

```bash
# Run with sudo for stealth scanning
sudo portzilla scan target --stealth-mode

# Or use regular TCP scanning without sudo
portzilla scan target --scan-type quick
```

"Database locked" or "database error"

Problem: Database connection issues.

Solution:

```bash
# Check if another process is using the database
fuser portzilla.db

# Rebuild database (WARNING: loses existing data)
portzilla db-rebuild

# Check database file permissions
chmod 644 portzilla.db
```

"Out of memory" during large scans

Problem: System runs out of memory during large scans.

Solution:

```bash
# Reduce thread count and chunk size
portzilla scan target --threads 50 --chunk-size 50

# Increase system swap space
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Network Issues

"Connection timeout" for all ports

Problem: All connection attempts timeout.

Solution:

```bash
# Increase timeout value
portzilla scan target --timeout 5000

# Check firewall rules
sudo iptables -L

# Verify network connectivity
ping target
```

"Host not found" errors

Problem: DNS resolution fails.

Solution:

```bash
# Use IP address instead of hostname
portzilla scan 192.168.1.1 --scan-type quick

# Check DNS configuration
cat /etc/resolv.conf

# Try different DNS server
echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf
```

"No route to host"

Problem: Network route to target doesn't exist.

Solution:

```bash
# Check routing table
ip route

# Verify target is reachable
traceroute target

# Use different network interface if available
sudo ip route add target via gateway
```

Performance Issues

Slow scanning speed

Problem: Scans take longer than expected.

Solution:

```bash
# Increase thread count
portzilla scan target --threads 500

# Reduce timeout for local networks
portzilla scan target --timeout 100

# Use quick scan for common ports only
portzilla scan target --scan-type quick
```

High CPU usage

Problem: Port-ZiLLA uses too much CPU.

Solution:

```bash
# Reduce thread count
portzilla scan target --threads 50

# Use smaller chunk sizes
portzilla scan target --chunk-size 25

# Set CPU affinity (Linux)
taskset -c 0-3 portzilla scan target
```

Docker Issues

"Cannot connect to Docker daemon"

Problem: Docker service not running.

Solution:

```bash
# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker
```

"Volume mount permission denied"

Problem: Docker can't access host directories.

Solution:

```bash
# Change directory ownership
sudo chown -R 1000:1000 ./data ./exports ./logs

# Or use named volumes instead of bind mounts
docker volume create portzilla_data
```

"Container exits immediately"

Problem: Docker container starts and stops.

Solution:

```bash
# Check container logs
docker logs portzilla

# Run in foreground for debugging
docker run -it portzilla interactive

# Check health status
docker inspect portzilla | jq '.[].State.Health'
```

Platform-Specific Issues

WSL1/WSL2 Issues

Network scanning doesn't work:

```bash
# Use Windows IP from WSL
cat /etc/resolv.conf | grep nameserver | awk '{print $2}'

# Scan Windows host from WSL
portzilla scan $(cat /etc/resolv.conf | grep nameserver | awk '{print $2}')
```

File system performance:

```bash
# Store database in WSL file system, not mounted Windows drives
mkdir -p ~/portzilla-data
export DATABASE_URL=sqlite:~/portzilla-data/portzilla.db
```

Termux Issues

Storage permissions:

```bash
# Request storage permissions
termux-setup-storage

# Use Termux home directory
export DATABASE_URL=sqlite:~/portzilla.db
```

Network limitations:

```bash
# Some network operations may require root on Android
# Use lower thread counts
portzilla scan target --threads 25
```

API Issues

"Authentication failed"

Problem: API requests return 401 Unauthorized.

Solution:

```bash
# Check API key configuration
portzilla config show | grep api_key

# Regenerate API key
portzilla config edit
```

"Rate limit exceeded"

Problem: API requests are being throttled.

Solution:

```bash
# Check rate limit settings
portzilla config show | grep rate_limit

# Increase rate limits in configuration
portzilla config edit
```

Logging and Debugging

Enable verbose logging

```bash
# Run with debug output
portzilla scan target --debug

# Set log level via environment
RUST_LOG=debug portzilla scan target

# Check application logs
tail -f logs/portzilla.log
```

Generate debug report

```bash
# Create system information report
portzilla debug-info

# Check application health
portzilla health-check --verbose
```

Recovery Procedures

Database corruption

```bash
# Backup current database
cp data/portzilla.db data/portzilla.db.backup

# Attempt repair
sqlite3 data/portzilla.db "PRAGMA integrity_check;"

# Rebuild if necessary
portzilla db-rebuild
```

Configuration reset

```bash
# Backup current config
cp config/default.toml config/default.toml.backup

# Restore default configuration
portzilla config-reset
```

Getting Help

If you encounter issues not covered here:

1. Check logs: tail -f logs/portzilla.log
2. Enable debug mode: portzilla --debug [command]
3. Create issue: GitHub Issues
4. Email support: cyberzilla.systems@gmail.com

When reporting issues, please include:

· Port-ZiLLA version
· Operating system and version
· Command used and full output
· Relevant log entries

```
