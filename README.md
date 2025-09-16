# nethogs Installation Guide

nethogs is a free and open-source bandwidth monitor. NetHogs groups bandwidth by process

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 128MB minimum
  - Storage: 100MB for data
  - Network: CLI tool
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port N/A (default nethogs port)
  - None
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install nethogs
sudo dnf install -y nethogs

# Enable and start service
sudo systemctl enable --now nethogs

# Configure firewall
sudo firewall-cmd --permanent --add-port=N/A/tcp
sudo firewall-cmd --reload

# Verify installation
nethogs --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install nethogs
sudo apt install -y nethogs

# Enable and start service
sudo systemctl enable --now nethogs

# Configure firewall
sudo ufw allow N/A

# Verify installation
nethogs --version
```

### Arch Linux

```bash
# Install nethogs
sudo pacman -S nethogs

# Enable and start service
sudo systemctl enable --now nethogs

# Verify installation
nethogs --version
```

### Alpine Linux

```bash
# Install nethogs
apk add --no-cache nethogs

# Enable and start service
rc-update add nethogs default
rc-service nethogs start

# Verify installation
nethogs --version
```

### openSUSE/SLES

```bash
# Install nethogs
sudo zypper install -y nethogs

# Enable and start service
sudo systemctl enable --now nethogs

# Configure firewall
sudo firewall-cmd --permanent --add-port=N/A/tcp
sudo firewall-cmd --reload

# Verify installation
nethogs --version
```

### macOS

```bash
# Using Homebrew
brew install nethogs

# Start service
brew services start nethogs

# Verify installation
nethogs --version
```

### FreeBSD

```bash
# Using pkg
pkg install nethogs

# Enable in rc.conf
echo 'nethogs_enable="YES"' >> /etc/rc.conf

# Start service
service nethogs start

# Verify installation
nethogs --version
```

### Windows

```bash
# Using Chocolatey
choco install nethogs

# Or using Scoop
scoop install nethogs

# Verify installation
nethogs --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/nethogs

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
nethogs --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable nethogs

# Start service
sudo systemctl start nethogs

# Stop service
sudo systemctl stop nethogs

# Restart service
sudo systemctl restart nethogs

# Check status
sudo systemctl status nethogs

# View logs
sudo journalctl -u nethogs -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add nethogs default

# Start service
rc-service nethogs start

# Stop service
rc-service nethogs stop

# Restart service
rc-service nethogs restart

# Check status
rc-service nethogs status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'nethogs_enable="YES"' >> /etc/rc.conf

# Start service
service nethogs start

# Stop service
service nethogs stop

# Restart service
service nethogs restart

# Check status
service nethogs status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start nethogs
brew services stop nethogs
brew services restart nethogs

# Check status
brew services list | grep nethogs
```

### Windows Service Manager

```powershell
# Start service
net start nethogs

# Stop service
net stop nethogs

# Using PowerShell
Start-Service nethogs
Stop-Service nethogs
Restart-Service nethogs

# Check status
Get-Service nethogs
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream nethogs_backend {
    server 127.0.0.1:N/A;
}

server {
    listen 80;
    server_name nethogs.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name nethogs.example.com;

    ssl_certificate /etc/ssl/certs/nethogs.example.com.crt;
    ssl_certificate_key /etc/ssl/private/nethogs.example.com.key;

    location / {
        proxy_pass http://nethogs_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName nethogs.example.com
    Redirect permanent / https://nethogs.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName nethogs.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/nethogs.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/nethogs.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:N/A/
    ProxyPassReverse / http://127.0.0.1:N/A/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend nethogs_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/nethogs.pem
    redirect scheme https if !{ ssl_fc }
    default_backend nethogs_backend

backend nethogs_backend
    balance roundrobin
    server nethogs1 127.0.0.1:N/A check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R nethogs:nethogs /etc/nethogs
sudo chmod 750 /etc/nethogs

# Configure firewall
sudo firewall-cmd --permanent --add-port=N/A/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status nethogs

# View logs
sudo journalctl -u nethogs -f

# Monitor resource usage
top -p $(pgrep nethogs)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/nethogs"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/nethogs-backup-$DATE.tar.gz" /etc/nethogs /var/lib/nethogs

echo "Backup completed: $BACKUP_DIR/nethogs-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop nethogs

# Restore from backup
tar -xzf /backup/nethogs/nethogs-backup-*.tar.gz -C /

# Start service
sudo systemctl start nethogs
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u nethogs -n 100
sudo tail -f /var/log/nethogs/nethogs.log

# Check configuration
nethogs --version

# Check permissions
ls -la /etc/nethogs
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep N/A

# Test connectivity
telnet localhost N/A

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep nethogs)

# Check disk I/O
iotop -p $(pgrep nethogs)

# Check connections
ss -an | grep N/A
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  nethogs:
    image: nethogs:latest
    ports:
      - "N/A:N/A"
    volumes:
      - ./config:/etc/nethogs
      - ./data:/var/lib/nethogs
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update nethogs

# Debian/Ubuntu
sudo apt update && sudo apt upgrade nethogs

# Arch Linux
sudo pacman -Syu nethogs

# Alpine Linux
apk update && apk upgrade nethogs

# openSUSE
sudo zypper update nethogs

# FreeBSD
pkg update && pkg upgrade nethogs

# Always backup before updates
tar -czf /backup/nethogs-pre-update-$(date +%Y%m%d).tar.gz /etc/nethogs

# Restart after updates
sudo systemctl restart nethogs
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/nethogs

# Clean old logs
find /var/log/nethogs -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/nethogs
```

## Additional Resources

- Official Documentation: https://docs.nethogs.org/
- GitHub Repository: https://github.com/nethogs/nethogs
- Community Forum: https://forum.nethogs.org/
- Best Practices Guide: https://docs.nethogs.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
