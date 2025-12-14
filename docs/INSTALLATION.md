# OnBoardTwin_Darkness Installation Guide

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Pre-Installation Checklist](#pre-installation-checklist)
3. [Installation Methods](#installation-methods)
4. [Platform-Specific Instructions](#platform-specific-instructions)
5. [Configuration](#configuration)
6. [Verification](#verification)
7. [Upgrading](#upgrading)
8. [Uninstallation](#uninstallation)

## System Requirements

### Minimum Requirements

**Hardware:**
- Processor: Dual-core 2.0 GHz or higher
- RAM: 4 GB
- Storage: 500 MB available space
- Display: 1280x720 resolution
- Network: Ethernet or Wi-Fi connectivity

**Software:**
- Operating System:
  - Windows 10 or later
  - macOS 10.15 (Catalina) or later
  - Linux (Ubuntu 20.04+, Debian 10+, Fedora 33+, or equivalent)
- Web Browser:
  - Chrome 90+
  - Firefox 88+
  - Safari 14+
  - Edge 90+

### Recommended Requirements

**Hardware:**
- Processor: Quad-core 3.0 GHz or higher
- RAM: 8 GB or more
- Storage: 2 GB available space (SSD recommended)
- Display: 1920x1080 resolution or higher
- Network: Gigabit Ethernet

**Software:**
- Latest version of supported operating systems
- Latest version of supported web browsers
- Dedicated graphics card for enhanced visualization

## Pre-Installation Checklist

Before installing OnBoardTwin_Darkness, ensure you have:

- [ ] Administrator/root access to the installation machine
- [ ] Network connectivity configured
- [ ] Firewall rules configured (if applicable)
- [ ] Valid license key (if required)
- [ ] Backup of any existing configuration
- [ ] All system requirements met
- [ ] Installation files downloaded

## Installation Methods

OnBoardTwin_Darkness can be installed using several methods:

1. **Standalone Installation** - Install directly on your machine
2. **Docker Container** - Run in an isolated container
3. **Cloud Deployment** - Deploy to cloud infrastructure
4. **Source Build** - Build from source code

Choose the method that best fits your environment and requirements.

---

## Method 1: Standalone Installation

### Windows Installation

![Windows Installer](images/windows-installer.png)
*Figure 1: Windows installation wizard*

**Step-by-Step Instructions:**

1. **Download the Installer**
   ```
   Download: OnBoardTwin_Darkness-Setup-x64.exe
   ```

2. **Run the Installer**
   - Double-click `OnBoardTwin_Darkness-Setup-x64.exe`
   - Click "Yes" when prompted by User Account Control
   
3. **Installation Wizard**
   
   ![Installation Options](images/install-options-windows.png)
   *Figure 2: Windows installation options*
   
   - **Welcome Screen**: Click "Next"
   - **License Agreement**: Read and accept, click "Next"
   - **Installation Location**: 
     - Default: `C:\Program Files\OnBoardTwin_Darkness`
     - Click "Browse" to change location
     - Ensure sufficient disk space
     - Click "Next"
   
   - **Component Selection**:
     - ✓ Core Application (required)
     - ✓ Web Interface (recommended)
     - ✓ Documentation (recommended)
     - ☐ Development Tools (optional)
     - ☐ Sample Data (optional)
     - Click "Next"
   
   - **Start Menu Folder**:
     - Default: OnBoardTwin_Darkness
     - Click "Next"
   
   - **Additional Options**:
     - ✓ Create desktop shortcut
     - ✓ Add to system PATH
     - ✓ Start on system boot
     - Click "Next"

4. **Installation Progress**
   - Wait for files to be copied and configured
   - This may take 2-5 minutes

5. **Completion**
   - ✓ Launch OnBoardTwin_Darkness
   - Click "Finish"

**Post-Installation Steps:**

```batch
REM Verify installation
"C:\Program Files\OnBoardTwin_Darkness\bin\obt-darkness.exe" --version

REM Start the service
net start OnBoardTwinDarkness

REM Access the web interface
REM Open browser to http://localhost:8080
```

### macOS Installation

![macOS Installer](images/macos-installer.png)
*Figure 3: macOS installation package*

**Step-by-Step Instructions:**

1. **Download the Package**
   ```
   Download: OnBoardTwin_Darkness-macOS.dmg
   ```

2. **Open the DMG**
   - Double-click `OnBoardTwin_Darkness-macOS.dmg`
   - Wait for the disk image to mount

3. **Install the Application**
   
   ![macOS Installation](images/macos-install-drag.png)
   *Figure 4: Drag to Applications folder*
   
   - Drag the OnBoardTwin_Darkness icon to the Applications folder
   - Wait for the copy to complete
   - Eject the disk image

4. **First Launch**
   - Open Applications folder
   - Double-click OnBoardTwin_Darkness
   - Click "Open" when prompted about unverified developer
   
   ![Security Warning](images/macos-security-warning.png)
   *Figure 5: macOS security warning*

5. **Grant Permissions**
   - Allow network connections when prompted
   - Grant necessary system permissions

**Post-Installation Steps:**

```bash
# Verify installation
/Applications/OnBoardTwin_Darkness.app/Contents/MacOS/obt-darkness --version

# Start the service
launchctl load ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist

# Access the web interface
# Open browser to http://localhost:8080
```

### Linux Installation

![Linux Installation](images/linux-terminal-install.png)
*Figure 6: Linux terminal installation*

**Debian/Ubuntu:**

```bash
# Download the package
wget https://github.com/b3zControls/OnBoardTwin_Darkness/releases/latest/download/onboardtwin-darkness_amd64.deb

# Install dependencies
sudo apt update
sudo apt install -y curl wget ca-certificates

# Install the package
sudo dpkg -i onboardtwin-darkness_amd64.deb

# Fix any dependency issues
sudo apt-get install -f

# Enable and start the service
sudo systemctl enable onboardtwin-darkness
sudo systemctl start onboardtwin-darkness

# Check status
sudo systemctl status onboardtwin-darkness
```

**Red Hat/Fedora/CentOS:**

```bash
# Download the package
wget https://github.com/b3zControls/OnBoardTwin_Darkness/releases/latest/download/onboardtwin-darkness.x86_64.rpm

# Install the package
sudo dnf install -y onboardtwin-darkness.x86_64.rpm
# or for older systems:
sudo yum install -y onboardtwin-darkness.x86_64.rpm

# Enable and start the service
sudo systemctl enable onboardtwin-darkness
sudo systemctl start onboardtwin-darkness

# Check status
sudo systemctl status onboardtwin-darkness
```

**Generic Linux (Binary):**

```bash
# Download the binary
wget https://github.com/b3zControls/OnBoardTwin_Darkness/releases/latest/download/onboardtwin-darkness-linux-amd64.tar.gz

# Extract
tar -xzf onboardtwin-darkness-linux-amd64.tar.gz
cd onboardtwin-darkness

# Run the installer
sudo ./install.sh

# Start the service
sudo systemctl start onboardtwin-darkness
```

---

## Method 2: Docker Installation

![Docker Installation](images/docker-setup.png)
*Figure 7: Docker container setup*

**Prerequisites:**
- Docker Engine 20.10+ installed
- Docker Compose 1.29+ (optional, for orchestration)

**Quick Start with Docker:**

```bash
# Pull the official image
docker pull b3zcontrols/onboardtwin-darkness:latest

# Run the container
docker run -d \
  --name onboardtwin-darkness \
  -p 8080:8080 \
  -p 8443:8443 \
  -v obt-data:/var/lib/onboardtwin \
  -v obt-config:/etc/onboardtwin \
  --restart unless-stopped \
  b3zcontrols/onboardtwin-darkness:latest

# Check container status
docker ps | grep onboardtwin-darkness

# View logs
docker logs -f onboardtwin-darkness
```

**Docker Compose Setup:**

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  onboardtwin-darkness:
    image: b3zcontrols/onboardtwin-darkness:latest
    container_name: onboardtwin-darkness
    ports:
      - "8080:8080"
      - "8443:8443"
    volumes:
      - obt-data:/var/lib/onboardtwin
      - obt-config:/etc/onboardtwin
      - ./custom-config.yml:/etc/onboardtwin/config.yml
    environment:
      - OBT_LOG_LEVEL=info
      - OBT_DB_TYPE=sqlite
      - OBT_ENABLE_AUTH=true
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

volumes:
  obt-data:
  obt-config:
```

Start with Docker Compose:

```bash
# Start the services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the services
docker-compose down
```

---

## Method 3: Cloud Deployment

### AWS Deployment

![AWS Architecture](images/aws-deployment.png)
*Figure 8: AWS deployment architecture*

**Using AWS EC2:**

```bash
# Launch an EC2 instance (Amazon Linux 2 or Ubuntu)
# SSH into the instance

# Update system
sudo yum update -y  # Amazon Linux
# or
sudo apt update && sudo apt upgrade -y  # Ubuntu

# Install Docker
sudo yum install -y docker  # Amazon Linux
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, then pull and run
docker pull b3zcontrols/onboardtwin-darkness:latest
docker run -d -p 80:8080 --name obt b3zcontrols/onboardtwin-darkness:latest
```

**Using AWS ECS:**

See `deployment/aws-ecs/` for CloudFormation templates and task definitions.

### Azure Deployment

**Using Azure Container Instances:**

```bash
# Create resource group
az group create --name obt-rg --location eastus

# Deploy container
az container create \
  --resource-group obt-rg \
  --name onboardtwin-darkness \
  --image b3zcontrols/onboardtwin-darkness:latest \
  --dns-name-label obt-darkness \
  --ports 8080 8443

# Get the public IP
az container show \
  --resource-group obt-rg \
  --name onboardtwin-darkness \
  --query ipAddress.fqdn
```

### Google Cloud Deployment

**Using Google Cloud Run:**

```bash
# Deploy to Cloud Run
gcloud run deploy onboardtwin-darkness \
  --image b3zcontrols/onboardtwin-darkness:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --port 8080
```

---

## Method 4: Build from Source

![Build Process](images/build-from-source.png)
*Figure 9: Building from source*

**Prerequisites:**
- Git
- Node.js 16+ (if web frontend)
- Python 3.8+ or Go 1.18+ (depending on backend)
- Build tools (gcc, make)

**Clone and Build:**

```bash
# Clone the repository
git clone https://github.com/b3zControls/OnBoardTwin_Darkness.git
cd OnBoardTwin_Darkness

# Install dependencies
npm install  # or pip install -r requirements.txt

# Build the project
npm run build  # or make build

# Run tests (optional)
npm test  # or make test

# Install locally
sudo npm install -g .  # or sudo make install

# Start the application
onboardtwin-darkness start
```

---

## Configuration

### Initial Configuration

After installation, configure OnBoardTwin_Darkness:

![Configuration File](images/config-file-example.png)
*Figure 10: Configuration file example*

**Configuration File Location:**
- Windows: `C:\ProgramData\OnBoardTwin_Darkness\config.yml`
- macOS: `/Library/Application Support/OnBoardTwin_Darkness/config.yml`
- Linux: `/etc/onboardtwin/config.yml`

**Basic Configuration:**

```yaml
# config.yml
server:
  host: 0.0.0.0
  port: 8080
  https_port: 8443
  ssl_enabled: false

database:
  type: sqlite
  path: /var/lib/onboardtwin/data.db

logging:
  level: info
  file: /var/log/onboardtwin/app.log

authentication:
  enabled: true
  default_username: admin
  default_password: changeme  # CHANGE THIS!

features:
  dark_mode_default: true
  auto_sync: true
  data_retention_days: 90
```

### Network Configuration

**Firewall Rules:**

Allow these ports:
- TCP 8080 (HTTP)
- TCP 8443 (HTTPS, if SSL enabled)
- TCP 1883 (MQTT, if using MQTT connections)

**Windows Firewall:**
```batch
netsh advfirewall firewall add rule name="OnBoardTwin HTTP" dir=in action=allow protocol=TCP localport=8080
netsh advfirewall firewall add rule name="OnBoardTwin HTTPS" dir=in action=allow protocol=TCP localport=8443
```

**Linux iptables:**
```bash
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8443 -j ACCEPT
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

**Linux firewalld:**
```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --reload
```

### SSL/TLS Configuration

![SSL Setup](images/ssl-configuration.png)
*Figure 11: SSL/TLS configuration*

**Generate Self-Signed Certificate (for testing):**

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/onboardtwin/ssl/server.key \
  -out /etc/onboardtwin/ssl/server.crt \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"
```

**Update config.yml:**

```yaml
server:
  ssl_enabled: true
  ssl_cert: /etc/onboardtwin/ssl/server.crt
  ssl_key: /etc/onboardtwin/ssl/server.key
```

---

## Verification

### Installation Verification

**1. Check Service Status:**

```bash
# Windows
sc query OnBoardTwinDarkness

# macOS
launchctl list | grep onboardtwin

# Linux
systemctl status onboardtwin-darkness
```

**2. Verify Web Interface:**

![Health Check](images/installation-verification.png)
*Figure 12: Installation verification*

- Open browser to `http://localhost:8080`
- You should see the login screen
- Check `/health` endpoint: `http://localhost:8080/health`

**3. Check Logs:**

```bash
# Windows
type "C:\ProgramData\OnBoardTwin_Darkness\logs\app.log"

# macOS/Linux
tail -f /var/log/onboardtwin/app.log
```

**4. Run Diagnostics:**

```bash
# Run built-in diagnostics
onboardtwin-darkness diagnose

# Expected output:
# ✓ Service running
# ✓ Database accessible
# ✓ Network ports open
# ✓ Configuration valid
```

---

## Upgrading

### Upgrade Process

![Upgrade Process](images/upgrade-process.png)
*Figure 13: Upgrade workflow*

**Before Upgrading:**

1. **Backup Configuration and Data:**
   ```bash
   # Linux/macOS
   sudo tar -czf obt-backup-$(date +%Y%m%d).tar.gz \
     /etc/onboardtwin \
     /var/lib/onboardtwin
   
   # Windows
   # Use Windows Backup or copy folders manually
   ```

2. **Check Release Notes:**
   - Review breaking changes
   - Note new features and fixes
   - Check compatibility

3. **Stop the Service:**
   ```bash
   # Windows
   net stop OnBoardTwinDarkness
   
   # macOS
   launchctl unload ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist
   
   # Linux
   sudo systemctl stop onboardtwin-darkness
   ```

**Upgrade Steps:**

**Windows:**
```batch
REM Download new installer
REM Run installer - it will detect existing installation
OnBoardTwin_Darkness-Setup-x64.exe /S /upgrade

REM Start the service
net start OnBoardTwinDarkness
```

**macOS:**
```bash
# Download new DMG
# Install over existing application
# Restart the service
launchctl load ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist
```

**Linux:**
```bash
# Download new package
wget https://github.com/b3zControls/OnBoardTwin_Darkness/releases/latest/download/onboardtwin-darkness_amd64.deb

# Upgrade
sudo apt install ./onboardtwin-darkness_amd64.deb

# Restart service
sudo systemctl restart onboardtwin-darkness
```

**Docker:**
```bash
# Pull latest image
docker pull b3zcontrols/onboardtwin-darkness:latest

# Stop and remove old container
docker stop onboardtwin-darkness
docker rm onboardtwin-darkness

# Start new container (data persists in volumes)
docker run -d \
  --name onboardtwin-darkness \
  -p 8080:8080 \
  -v obt-data:/var/lib/onboardtwin \
  -v obt-config:/etc/onboardtwin \
  b3zcontrols/onboardtwin-darkness:latest
```

---

## Uninstallation

### Complete Removal

**Windows:**

1. **Using Control Panel:**
   - Open Control Panel → Programs → Uninstall a program
   - Select "OnBoardTwin_Darkness"
   - Click "Uninstall"
   - Follow the wizard

2. **Remove User Data (optional):**
   ```batch
   rmdir /s "C:\ProgramData\OnBoardTwin_Darkness"
   rmdir /s "%APPDATA%\OnBoardTwin_Darkness"
   ```

**macOS:**

```bash
# Stop the service
launchctl unload ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist

# Remove application
sudo rm -rf /Applications/OnBoardTwin_Darkness.app

# Remove user data (optional)
rm -rf ~/Library/Application\ Support/OnBoardTwin_Darkness
rm -rf ~/Library/Preferences/com.b3zcontrols.obt-darkness.plist
```

**Linux:**

```bash
# Stop and disable service
sudo systemctl stop onboardtwin-darkness
sudo systemctl disable onboardtwin-darkness

# Remove package
sudo apt remove onboardtwin-darkness  # Debian/Ubuntu
sudo dnf remove onboardtwin-darkness  # Fedora/RHEL

# Remove configuration and data (optional)
sudo rm -rf /etc/onboardtwin
sudo rm -rf /var/lib/onboardtwin
sudo rm -rf /var/log/onboardtwin
```

**Docker:**

```bash
# Stop and remove container
docker stop onboardtwin-darkness
docker rm onboardtwin-darkness

# Remove image
docker rmi b3zcontrols/onboardtwin-darkness

# Remove volumes (WARNING: deletes all data)
docker volume rm obt-data obt-config
```

---

## Getting Help

If you encounter issues during installation:

1. Check the [Troubleshooting Guide](TROUBLESHOOTING.md)
2. Review the [FAQ](FAQ.md)
3. Search [GitHub Issues](https://github.com/b3zControls/OnBoardTwin_Darkness/issues)
4. Contact support at support@b3zcontrols.com

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Maintained by**: b3zControls Documentation Team
