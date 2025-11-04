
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