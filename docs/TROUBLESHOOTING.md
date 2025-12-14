# OnBoardTwin_Darkness Troubleshooting Guide

## Table of Contents

1. [General Troubleshooting Steps](#general-troubleshooting-steps)
2. [Installation Issues](#installation-issues)
3. [Connection Problems](#connection-problems)
4. [Performance Issues](#performance-issues)
5. [UI and Display Issues](#ui-and-display-issues)
6. [Data Issues](#data-issues)
7. [Authentication and Security](#authentication-and-security)
8. [System-Specific Issues](#system-specific-issues)
9. [Error Messages](#error-messages)
10. [Diagnostic Tools](#diagnostic-tools)

---

## General Troubleshooting Steps

Before diving into specific issues, try these general steps:

![Troubleshooting Flowchart](images/troubleshooting-flowchart.png)
*Figure 1: General troubleshooting flowchart*

### 1. Check System Status

```bash
# Check if service is running
# Windows:
sc query OnBoardTwinDarkness

# macOS:
launchctl list | grep onboardtwin

# Linux:
systemctl status onboardtwin-darkness
```

### 2. Review Logs

![Log Viewer](images/log-viewer.png)
*Figure 2: Log viewer interface*

**Log Locations:**
- **Windows**: `C:\ProgramData\OnBoardTwin_Darkness\logs\app.log`
- **macOS**: `/Library/Logs/OnBoardTwin_Darkness/app.log`
- **Linux**: `/var/log/onboardtwin/app.log`
- **Docker**: `docker logs onboardtwin-darkness`

```bash
# View logs in real-time
tail -f /var/log/onboardtwin/app.log

# Search for errors
grep -i error /var/log/onboardtwin/app.log

# View last 100 lines
tail -n 100 /var/log/onboardtwin/app.log
```

### 3. Restart the Service

```bash
# Windows
net stop OnBoardTwinDarkness && net start OnBoardTwinDarkness

# macOS
launchctl unload ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist
launchctl load ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist

# Linux
sudo systemctl restart onboardtwin-darkness

# Docker
docker restart onboardtwin-darkness
```

### 4. Clear Cache and Temporary Files

**Browser Cache:**
- Chrome/Edge: Ctrl+Shift+Delete → Clear browsing data
- Firefox: Ctrl+Shift+Delete → Clear recent history
- Safari: Cmd+Option+E → Empty caches

**Application Cache:**
```bash
# Linux/macOS
rm -rf ~/.cache/onboardtwin/

# Windows
rmdir /s "%LOCALAPPDATA%\OnBoardTwin_Darkness\Cache"
```

---

## Installation Issues

### Issue: Installation Fails to Complete

![Installation Error](images/install-error.png)
*Figure 3: Common installation error*

**Symptoms:**
- Installer stops midway
- Error message during installation
- Installation wizard crashes

**Solutions:**

1. **Check System Requirements**
   - Verify you meet minimum requirements
   - Ensure sufficient disk space (at least 1 GB free)
   - Check Windows version, macOS version, or Linux distribution

2. **Run as Administrator**
   - Windows: Right-click installer → Run as Administrator
   - Linux: Use `sudo` prefix
   - macOS: Authenticate when prompted

3. **Disable Antivirus Temporarily**
   - Some antivirus software blocks installation
   - Temporarily disable and retry
   - Re-enable after installation

4. **Check Installation Log**
   ```bash
   # Windows
   type "%TEMP%\OnBoardTwin_Darkness_Install.log"
   
   # macOS
   cat /var/log/install.log | grep -i onboardtwin
   
   # Linux
   cat /var/log/dpkg.log | grep onboardtwin
   ```

### Issue: Cannot Start After Installation

**Symptoms:**
- Service fails to start
- Application crashes on launch
- "Service not found" error

**Solutions:**

1. **Verify Installation**
   ```bash
   # Check if files exist
   # Windows:
   dir "C:\Program Files\OnBoardTwin_Darkness"
   
   # macOS:
   ls -la /Applications/OnBoardTwin_Darkness.app
   
   # Linux:
   dpkg -L onboardtwin-darkness
   ```

2. **Check Port Availability**
   ```bash
   # Check if port 8080 is in use
   # Windows:
   netstat -ano | findstr :8080
   
   # macOS/Linux:
   lsof -i :8080
   netstat -tulpn | grep :8080
   ```
   
   If port is in use, either:
   - Stop the conflicting service
   - Change OnBoardTwin port in config.yml

3. **Verify Permissions**
   ```bash
   # Linux: Fix ownership
   sudo chown -R onboardtwin:onboardtwin /var/lib/onboardtwin
   sudo chmod -R 755 /var/lib/onboardtwin
   
   # Check service file permissions
   sudo chmod 644 /etc/systemd/system/onboardtwin-darkness.service
   sudo systemctl daemon-reload
   ```

### Issue: Dependencies Missing

**Symptoms:**
- "Missing library" errors
- "Command not found" errors
- DLL errors on Windows

**Solutions:**

**Windows:**
```batch
REM Install Visual C++ Redistributables
REM Download from Microsoft website
REM Install both x86 and x64 versions
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt-get update
sudo apt-get install -f  # Fix broken dependencies
sudo apt-get install libssl-dev libcurl4-openssl-dev
```

**Linux (RHEL/Fedora):**
```bash
sudo dnf install openssl-devel libcurl-devel
```

**macOS:**
```bash
# Install Homebrew if not present
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install openssl curl
```

---

## Connection Problems

### Issue: Cannot Access Web Interface

![Connection Error](images/connection-error.png)
*Figure 4: Connection refused error*

**Symptoms:**
- Browser shows "Connection refused"
- "This site can't be reached"
- Page times out

**Solutions:**

1. **Verify Service is Running**
   ```bash
   # Check process
   # Windows:
   tasklist | findstr obt-darkness
   
   # macOS/Linux:
   ps aux | grep obt-darkness
   ```

2. **Check URL**
   - Correct format: `http://localhost:8080` or `http://127.0.0.1:8080`
   - Not: `https://localhost:8080` (unless SSL is enabled)
   - Not: `http://localhost` (port is required)

3. **Verify Network Settings**
   ```bash
   # Test connectivity
   curl http://localhost:8080/health
   
   # Expected: {"status": "healthy"}
   ```

4. **Check Firewall**
   ```bash
   # Windows: Temporarily disable firewall
   # Or add exception for port 8080
   
   # Linux: Check iptables
   sudo iptables -L -n | grep 8080
   
   # If blocked, allow:
   sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
   ```

5. **Verify Configuration**
   ```yaml
   # Check config.yml
   server:
     host: 0.0.0.0  # Must be 0.0.0.0 or specific IP
     port: 8080     # Verify correct port
   ```

### Issue: Remote Access Not Working

**Symptoms:**
- Can access locally but not from other machines
- Connection timeout from remote clients

**Solutions:**

1. **Check Host Binding**
   ```yaml
   # config.yml - must bind to 0.0.0.0 for remote access
   server:
     host: 0.0.0.0  # NOT 127.0.0.1
     port: 8080
   ```

2. **Firewall Configuration**
   ```bash
   # Allow external access
   # Windows: Add inbound rule for port 8080
   
   # Linux:
   sudo ufw allow 8080/tcp  # UFW
   # or
   sudo firewall-cmd --permanent --add-port=8080/tcp  # firewalld
   sudo firewall-cmd --reload
   ```

3. **Network Testing**
   ```bash
   # From remote machine, test connectivity
   telnet <server-ip> 8080
   # or
   nc -zv <server-ip> 8080
   ```

### Issue: Device Connection Failed

![Device Connection Error](images/device-connection-error.png)
*Figure 5: Device connection failure*

**Symptoms:**
- "Connection refused" to external device
- "Timeout" errors
- Device shows as "Disconnected"

**Solutions:**

1. **Verify Device Settings**
   - Check IP address is correct
   - Verify port number
   - Ensure device is powered on and accessible

2. **Network Connectivity**
   ```bash
   # Ping the device
   ping <device-ip>
   
   # Check if port is open
   telnet <device-ip> <port>
   # or
   nc -zv <device-ip> <port>
   ```

3. **Check Credentials**
   - Verify username and password
   - Check API key is valid
   - Ensure device allows connections

4. **Protocol Settings**
   - Verify protocol type (HTTP, HTTPS, MQTT, etc.)
   - Check SSL/TLS settings if applicable
   - Confirm endpoint URL format

5. **Review Connection Logs**
   - Navigate to Settings → Connections
   - Select the failing connection
   - Click "View Logs"
   - Review error messages

---

## Performance Issues

### Issue: Slow Interface Response

![Performance Monitor](images/performance-monitor.png)
*Figure 6: Performance monitoring dashboard*

**Symptoms:**
- Slow page loads
- Delayed updates
- UI lag or freezing

**Solutions:**

1. **Check System Resources**
   ```bash
   # Windows
   taskmgr  # Open Task Manager
   
   # macOS
   top -o cpu
   
   # Linux
   top
   htop  # if installed
   ```
   
   Look for:
   - High CPU usage (>80%)
   - High memory usage (>90%)
   - Disk I/O bottlenecks

2. **Reduce Widget Count**
   - Limit to 6-8 widgets per dashboard
   - Remove unused widgets
   - Disable auto-refresh on less critical widgets

3. **Adjust Update Frequencies**
   - Change real-time updates to 5s or 10s intervals
   - Use 30s or 1m for non-critical data
   - Disable updates when not actively monitoring

4. **Clear Old Data**
   ```bash
   # Access maintenance mode
   http://localhost:8080/admin/maintenance
   
   # Or via command line
   onboardtwin-darkness cleanup --days 30
   ```

5. **Optimize Database**
   ```bash
   # SQLite optimization
   sqlite3 /var/lib/onboardtwin/data.db "VACUUM;"
   sqlite3 /var/lib/onboardtwin/data.db "ANALYZE;"
   ```

### Issue: High Memory Usage

**Symptoms:**
- Memory usage constantly increasing
- System becoming unresponsive
- Out of memory errors

**Solutions:**

1. **Restart Service**
   ```bash
   # Quick fix
   sudo systemctl restart onboardtwin-darkness
   ```

2. **Check for Memory Leaks**
   - Monitor memory over time
   - Note which operations cause increases
   - Report persistent leaks to support

3. **Limit Data Retention**
   ```yaml
   # config.yml
   features:
     data_retention_days: 30  # Reduce from 90
     max_log_entries: 10000
     auto_cleanup: true
   ```

4. **Increase System Memory**
   - Add more RAM if consistently maxed out
   - Recommended: 8 GB for production use

---

## UI and Display Issues

### Issue: Dark Mode Not Displaying Correctly

![Dark Mode Issue](images/dark-mode-issue.png)
*Figure 7: Dark mode display problem*

**Symptoms:**
- Text not visible
- Wrong colors
- Elements overlapping

**Solutions:**

1. **Force Theme Reload**
   - Settings → Appearance → Select theme
   - Click "Reset to Default"
   - Reselect "Darkness" theme

2. **Clear Browser Cache**
   - Hard reload: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (macOS)
   - Clear all cache and reload

3. **Check Browser Compatibility**
   - Update to latest browser version
   - Try different browser to isolate issue
   - Disable browser extensions temporarily

4. **Reset Custom CSS**
   ```bash
   # Remove custom styling
   rm ~/.config/onboardtwin/custom.css
   ```

### Issue: Widgets Not Loading

**Symptoms:**
- Blank widget areas
- "Loading..." that never completes
- Widget shows error icon

**Solutions:**

1. **Check Widget Configuration**
   - Right-click widget → Settings
   - Verify data source is configured
   - Check if data source is connected

2. **Browser Console Errors**
   - Press F12 to open developer tools
   - Check Console tab for errors
   - Look for network errors in Network tab

3. **Recreate Widget**
   - Remove problematic widget
   - Add new widget of same type
   - Reconfigure settings

### Issue: Charts Not Rendering

![Chart Rendering Issue](images/chart-rendering-issue.png)
*Figure 8: Chart rendering problem*

**Symptoms:**
- Empty chart areas
- No data displayed
- Console shows JavaScript errors

**Solutions:**

1. **Verify Data Availability**
   - Check if data source has data for selected time range
   - Try different time range
   - Verify data format is correct

2. **Check Browser WebGL**
   - Type `chrome://gpu` in Chrome (or equivalent)
   - Ensure WebGL is enabled
   - Update graphics drivers if needed

3. **Disable Hardware Acceleration**
   - Sometimes helps with rendering issues
   - Chrome: Settings → Advanced → System → Disable hardware acceleration
   - Restart browser

---

## Data Issues

### Issue: Missing or Incomplete Data

![Data Gap](images/data-gap-indicator.png)
*Figure 9: Data gap indicator*

**Symptoms:**
- Gaps in time-series data
- Missing historical data
- Incomplete exports

**Solutions:**

1. **Check Connection History**
   - Review connection logs for outages
   - Look for disconnection events
   - Verify data source reliability

2. **Verify Storage Space**
   ```bash
   # Check disk space
   df -h /var/lib/onboardtwin
   
   # Check database size
   du -sh /var/lib/onboardtwin/data.db
   ```

3. **Database Integrity Check**
   ```bash
   # SQLite integrity check
   sqlite3 /var/lib/onboardtwin/data.db "PRAGMA integrity_check;"
   ```

4. **Review Data Retention Policy**
   - Settings → Data Management
   - Check retention period
   - Verify auto-cleanup settings

### Issue: Incorrect Data Values

**Symptoms:**
- Data doesn't match source
- Unexpected spikes or drops
- Wrong units or scale

**Solutions:**

1. **Verify Data Mapping**
   - Settings → Connections → Select connection
   - Check data field mappings
   - Verify unit conversions

2. **Check Calibration**
   - Some sensors require calibration
   - Review device configuration
   - Compare with known good values

3. **Review Transformation Rules**
   - Settings → Data Processing
   - Check for active transformation rules
   - Disable temporarily to test

---

## Authentication and Security

### Issue: Cannot Login

![Login Error](images/login-error.png)
*Figure 10: Login authentication error*

**Symptoms:**
- "Invalid credentials" error
- Login button doesn't respond
- Account locked message

**Solutions:**

1. **Verify Credentials**
   - Check username spelling (case-sensitive)
   - Verify password (case-sensitive)
   - Try password reset if available

2. **Reset Default Admin Password**
   ```bash
   # Command line reset
   onboardtwin-darkness reset-password --user admin
   
   # Or edit config.yml and restart
   # Look for authentication section
   ```

3. **Check Account Status**
   ```bash
   # List users
   onboardtwin-darkness user list
   
   # Unlock user
   onboardtwin-darkness user unlock --username admin
   ```

4. **Disable Authentication Temporarily**
   ```yaml
   # config.yml - for troubleshooting only!
   authentication:
     enabled: false  # DANGEROUS - only for testing
   ```
   
   **Warning**: Only use this for troubleshooting, then re-enable!

### Issue: Session Keeps Expiring

**Symptoms:**
- Logged out frequently
- "Session expired" messages
- Must re-login often

**Solutions:**

1. **Adjust Session Timeout**
   ```yaml
   # config.yml
   authentication:
     session_timeout: 86400  # 24 hours in seconds
     remember_me_duration: 604800  # 7 days
   ```

2. **Check Browser Cookies**
   - Ensure cookies are enabled
   - Check cookie settings for localhost/domain
   - Clear cookies and re-login

3. **System Time Synchronization**
   ```bash
   # Sync time (requires NTP)
   sudo ntpdate pool.ntp.org  # Linux/macOS
   
   # Windows: Sync in Date & Time settings
   ```

---

## System-Specific Issues

### Windows-Specific Issues

**Issue: Service Won't Start**

```batch
REM Check Windows Event Viewer
eventvwr.msc
REM Navigate to: Windows Logs → Application
REM Filter for OnBoardTwin events

REM Verify service configuration
sc qc OnBoardTwinDarkness

REM Manually start with verbose logging
"C:\Program Files\OnBoardTwin_Darkness\bin\obt-darkness.exe" --debug
```

**Issue: Firewall Blocking**

```batch
REM Add firewall exception
netsh advfirewall firewall add rule name="OnBoardTwin HTTP" dir=in action=allow protocol=TCP localport=8080

REM Check existing rules
netsh advfirewall firewall show rule name=all | findstr OnBoardTwin
```

### macOS-Specific Issues

**Issue: "App is Damaged" Error**

```bash
# Remove quarantine attribute
xattr -d com.apple.quarantine /Applications/OnBoardTwin_Darkness.app

# Or allow in System Preferences
# System Preferences → Security & Privacy → Allow
```

**Issue: LaunchAgent Not Loading**

```bash
# Check LaunchAgent status
launchctl list | grep onboardtwin

# Reload LaunchAgent
launchctl unload ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist
launchctl load ~/Library/LaunchAgents/com.b3zcontrols.obt-darkness.plist

# Check for errors
cat /var/log/system.log | grep onboardtwin
```

### Linux-Specific Issues

**Issue: Systemd Service Fails**

```bash
# Check service status
sudo systemctl status onboardtwin-darkness -l

# View service journal
sudo journalctl -u onboardtwin-darkness -n 100 --no-pager

# Verify service file
sudo systemctl cat onboardtwin-darkness

# Reload after changes
sudo systemctl daemon-reload
sudo systemctl restart onboardtwin-darkness
```

**Issue: SELinux Blocking**

```bash
# Check SELinux status
getenforce

# View denials
sudo ausearch -m avc -ts recent | grep onboardtwin

# Temporarily set to permissive (for testing only!)
sudo setenforce 0

# Create policy for permanent fix
# See SELinux documentation
```

---

## Error Messages

### Common Error Messages and Solutions

**Error: "Port already in use"**
```
Solution: Change port in config.yml or stop conflicting service
```

**Error: "Database locked"**
```
Solution: 
1. Stop all OnBoardTwin instances
2. Remove lock file: rm /var/lib/onboardtwin/data.db-lock
3. Restart service
```

**Error: "SSL certificate invalid"**
```
Solution:
1. Regenerate certificate
2. Ensure certificate matches hostname
3. Check certificate expiration
```

**Error: "Out of memory"**
```
Solution:
1. Restart service
2. Reduce data retention period
3. Add more RAM
4. Optimize queries
```

**Error: "WebSocket connection failed"**
```
Solution:
1. Check proxy settings
2. Verify WebSocket support in proxy/firewall
3. Use polling mode as fallback
```

---

## Diagnostic Tools

### Built-in Diagnostics

![Diagnostic Tool](images/diagnostic-tool.png)
*Figure 11: Built-in diagnostic utility*

**Run Diagnostics:**

```bash
# Full system check
onboardtwin-darkness diagnose

# Check specific component
onboardtwin-darkness diagnose --component database
onboardtwin-darkness diagnose --component network
onboardtwin-darkness diagnose --component connections

# Generate diagnostic report
onboardtwin-darkness diagnose --report > diagnostic-report.txt
```

**Diagnostic Output Example:**
```
✓ Service Status: Running
✓ Database: Accessible
✓ Network Ports: Open (8080, 8443)
✓ Configuration: Valid
✓ Disk Space: 45 GB available
✗ Connection: device-01 (unreachable)
⚠ Memory: 85% used (consider increasing)
```

### Debug Mode

Enable debug logging for detailed troubleshooting:

```yaml
# config.yml
logging:
  level: debug  # Change from 'info'
  console: true
  file: /var/log/onboardtwin/debug.log
```

```bash
# Restart to apply
sudo systemctl restart onboardtwin-darkness

# Watch debug log
tail -f /var/log/onboardtwin/debug.log
```

### Network Diagnostics

```bash
# Test internal connectivity
curl -v http://localhost:8080/health

# Test external connectivity
curl -v http://<server-ip>:8080/health

# Check DNS resolution
nslookup <hostname>

# Trace route
traceroute <hostname>

# Check open ports
netstat -tulpn | grep onboardtwin
```

---

## Getting Additional Help

If these solutions don't resolve your issue:

1. **Collect Information:**
   - System details (OS, version)
   - OnBoardTwin version
   - Error messages (exact text)
   - Log files
   - Screenshots
   - Steps to reproduce

2. **Generate Support Bundle:**
   ```bash
   onboardtwin-darkness support-bundle > support-bundle.zip
   ```

3. **Check Resources:**
   - [FAQ](FAQ.md)
   - [GitHub Issues](https://github.com/b3zControls/OnBoardTwin_Darkness/issues)
   - [Documentation](USER_GUIDE.md)

4. **Contact Support:**
   - Email: support@b3zcontrols.com
   - Include support bundle
   - Describe issue in detail
   - Mention troubleshooting steps already tried

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Maintained by**: b3zControls Documentation Team
