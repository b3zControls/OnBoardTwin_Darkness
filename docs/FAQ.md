# OnBoardTwin_Darkness FAQ

## Table of Contents

1. [General Questions](#general-questions)
2. [Installation and Setup](#installation-and-setup)
3. [Features and Capabilities](#features-and-capabilities)
4. [Usage and Operations](#usage-and-operations)
5. [Data and Privacy](#data-and-privacy)
6. [Performance and Scaling](#performance-and-scaling)
7. [Integration and Compatibility](#integration-and-compatibility)
8. [Licensing and Support](#licensing-and-support)

---

## General Questions

### What is OnBoardTwin_Darkness?

OnBoardTwin_Darkness is a comprehensive onboard control and monitoring system designed specifically for operation in low-light or dark environments. It provides real-time digital twin representation of physical systems with an interface optimized to reduce eye strain and improve visibility in challenging lighting conditions.

### Why is it called "Darkness"?

The name reflects the system's primary design goal: optimal performance in dark or low-light environments. The interface uses high-contrast dark themes, carefully selected color schemes, and reduced brightness to ensure comfortable extended use without compromising functionality.

### Who should use OnBoardTwin_Darkness?

OnBoardTwin_Darkness is ideal for:
- Control room operators working in dimly lit environments
- Night shift personnel monitoring critical systems
- Marine and aviation operations
- Industrial facilities with 24/7 operations
- Data center monitoring staff
- Anyone requiring extended screen time in low-light conditions

### Is OnBoardTwin_Darkness open source?

OnBoardTwin_Darkness is licensed under the Apache License 2.0. See the [LICENSE](../LICENSE) file for complete details.

### What platforms does it support?

OnBoardTwin_Darkness supports:
- **Windows**: 10, 11, Server 2016+
- **macOS**: 10.15 (Catalina) and later
- **Linux**: Ubuntu 20.04+, Debian 10+, Fedora 33+, RHEL 8+
- **Docker**: Any platform supporting Docker 20.10+

### Is there a mobile version?

Currently, OnBoardTwin_Darkness is optimized for desktop and tablet displays. The web interface is responsive and works on mobile devices, but the full feature set is best experienced on larger screens. A dedicated mobile app is planned for future releases.

---

## Installation and Setup

### How do I install OnBoardTwin_Darkness?

See the comprehensive [Installation Guide](INSTALLATION.md) for detailed, platform-specific instructions. Quick summary:

- **Windows**: Download and run the installer
- **macOS**: Download DMG and drag to Applications
- **Linux**: Install via package manager (apt, dnf) or from source
- **Docker**: Pull and run the official container image

### What are the system requirements?

**Minimum:**
- 2-core CPU, 4 GB RAM, 500 MB disk space
- Modern web browser
- Network connectivity

**Recommended:**
- 4-core CPU, 8 GB RAM, 2 GB disk space (SSD)
- Dedicated graphics card
- Gigabit network

See [Installation Guide - System Requirements](INSTALLATION.md#system-requirements) for complete details.

### Do I need a license key?

OnBoardTwin_Darkness is open source and doesn't require a license key for basic use. Premium features or commercial support may require registration or licensing depending on your use case.

### Can I run it without installing?

Yes, you can run OnBoardTwin_Darkness using Docker without a traditional installation:

```bash
docker run -d -p 8080:8080 b3zcontrols/onboardtwin-darkness:latest
```

This is useful for testing or temporary deployments.

### How do I upgrade to a new version?

See [Installation Guide - Upgrading](INSTALLATION.md#upgrading) for detailed instructions. Generally:
1. Backup your data and configuration
2. Download the new version
3. Run the installer/updater
4. Restart the service

Your data and settings are preserved during upgrades.

### What's the default username and password?

**Default credentials:**
- Username: `admin`
- Password: `admin` or `changeme` (depending on version)

**⚠️ IMPORTANT**: Change the default password immediately after first login for security!

---

## Features and Capabilities

### What is a "digital twin" in this context?

A digital twin is a virtual representation of your physical system that updates in real-time. OnBoardTwin_Darkness creates synchronized visualizations of your devices, sensors, and processes, allowing you to monitor and control them remotely.

### Can I customize the interface?

Yes! OnBoardTwin_Darkness is highly customizable:
- **Themes**: Choose from dark, light, or auto themes
- **Layouts**: Create custom dashboard layouts
- **Widgets**: Add, remove, resize, and configure widgets
- **Colors**: Customize color schemes
- **Branding**: Add your logo and company information

See [User Guide - Customization](USER_GUIDE.md#customization) for details.

### What types of data sources can I connect to?

OnBoardTwin_Darkness supports various connection types:
- **HTTP/HTTPS**: REST APIs and web services
- **MQTT**: IoT device communication
- **WebSocket**: Real-time streaming data
- **Modbus**: Industrial automation devices
- **OPC UA**: Industrial communication standard
- **Database**: SQL and NoSQL databases
- **Custom**: Plugin-based custom integrations

### Does it support alerts and notifications?

Yes! The comprehensive alert system includes:
- Multiple priority levels (Critical, High, Medium, Low, Info)
- Configurable rules and triggers
- Multiple notification channels (in-app, email, SMS, webhooks)
- Alert history and acknowledgment tracking
- Quiet hours and notification frequency limits

See [User Guide - Alert Management](USER_GUIDE.md#2-alert-management) for complete details.

### Can I export data?

Yes, you can export data in multiple formats:
- **CSV**: For spreadsheet analysis
- **JSON**: For programmatic processing
- **Excel**: For business reporting
- **PDF**: For printed reports

Exports can be one-time or scheduled for automatic generation.

### Is there an API for integration?

Yes, OnBoardTwin_Darkness provides a comprehensive REST API for:
- Retrieving data
- Controlling connections
- Managing alerts
- Configuring settings
- Automating operations

API documentation is available in [docs/API_REFERENCE.md](API_REFERENCE.md).

### What visualization types are available?

OnBoardTwin_Darkness supports various visualization types:
- **Line Charts**: Time-series data
- **Bar Charts**: Comparative data
- **Area Charts**: Cumulative trends
- **Scatter Plots**: Correlation analysis
- **Gauges**: Real-time metrics
- **Tables**: Detailed data views
- **Maps**: Geographic visualization
- **Custom**: Plugin-based custom visualizations

---

## Usage and Operations

### How do I add a new data source?

1. Navigate to **Connections** in the sidebar
2. Click **Add Connection**
3. Fill in connection details (name, type, host, credentials)
4. Click **Test Connection** to verify
5. Click **Save** to add the connection

See [User Guide - Connection Management](USER_GUIDE.md#3-connection-management) for detailed instructions with screenshots.

### How often does data update?

Update frequency is configurable per widget:
- **Real-time**: 1 second
- **Fast**: 5 seconds
- **Normal**: 10 seconds
- **Slow**: 30 seconds
- **Very Slow**: 1 minute or more

Choose based on your data's nature and system performance.

### Can multiple users access the same instance?

Yes! OnBoardTwin_Darkness supports multi-user access with:
- Individual user accounts
- Role-based permissions
- Session management
- Concurrent access
- Activity logging

### How do I create a custom dashboard?

1. Click **Edit Layout** button (pencil icon)
2. Drag and drop widgets from the sidebar
3. Resize and arrange widgets as needed
4. Configure each widget's settings
5. Click **Save Layout**
6. Name your layout

You can create multiple layouts for different scenarios.

### Can I share my dashboard configuration?

Yes! You can:
- Export dashboard layouts as JSON files
- Share configuration files with team members
- Import pre-configured layouts
- Use template layouts as starting points

### What keyboard shortcuts are available?

Common shortcuts:
- `Ctrl/Cmd + K`: Quick search
- `Ctrl/Cmd + E`: Edit layout
- `Ctrl/Cmd + S`: Save changes
- `Ctrl/Cmd + 1-9`: Switch dashboards
- `F11`: Fullscreen

See [User Guide - Keyboard Shortcuts](USER_GUIDE.md#keyboard-shortcuts) for the complete list.

### How do I reset to factory defaults?

**Configuration only:**
```bash
onboardtwin-darkness reset-config
```

**Complete reset (WARNING: deletes all data):**
```bash
onboardtwin-darkness reset-all --confirm
```

Always backup before resetting!

---

## Data and Privacy

### Where is my data stored?

Data storage locations:
- **Windows**: `C:\ProgramData\OnBoardTwin_Darkness\`
- **macOS**: `/Library/Application Support/OnBoardTwin_Darkness/`
- **Linux**: `/var/lib/onboardtwin/`
- **Docker**: In named volumes (persists between container restarts)

### Is my data encrypted?

- **In transit**: Yes, when using HTTPS/SSL
- **At rest**: Depends on configuration; database encryption can be enabled
- **Credentials**: Stored hashed using industry-standard algorithms

### How long is data retained?

Default retention period is 90 days. You can configure this in settings:

```yaml
features:
  data_retention_days: 90  # Adjust as needed
```

Older data is automatically archived or deleted based on your configuration.

### Can I backup my data?

Yes! Recommended backup approach:

```bash
# Backup configuration and data
tar -czf obt-backup-$(date +%Y%m%d).tar.gz \
  /etc/onboardtwin \
  /var/lib/onboardtwin

# Restore from backup
tar -xzf obt-backup-20251214.tar.gz -C /
```

Automated backup scripts can be configured.

### Does OnBoardTwin_Darkness send data externally?

No. OnBoardTwin_Darkness does not send any data to external servers by default. All data processing happens locally unless you explicitly configure:
- Cloud storage
- Remote backups
- External notifications (email, SMS)

### How do I comply with GDPR or data regulations?

OnBoardTwin_Darkness provides tools for compliance:
- Data export (right to data portability)
- Data deletion (right to be forgotten)
- Access logs (audit trail)
- Encryption options (data protection)
- Configurable retention (data minimization)

Consult with your legal team for specific compliance requirements.

---

## Performance and Scaling

### How many devices can I monitor simultaneously?

Performance depends on your hardware, but typical limits:
- **Small deployment**: 10-50 devices on minimum spec hardware
- **Medium deployment**: 100-500 devices on recommended hardware
- **Large deployment**: 1000+ devices with optimized configuration and powerful hardware

### What if my system is slow?

See [Troubleshooting - Performance Issues](TROUBLESHOOTING.md#performance-issues) for detailed solutions. Quick tips:
- Reduce number of widgets
- Increase update intervals
- Clear old data
- Optimize database
- Upgrade hardware

### Can I run OnBoardTwin_Darkness in a cluster?

Clustering/high-availability configuration is planned for future releases. Currently, you can:
- Run multiple instances for different systems
- Use load balancers for web interface
- Separate database from application server

### How much network bandwidth does it use?

Bandwidth usage varies by configuration:
- **Minimal**: ~10 KB/s with few slow-updating widgets
- **Typical**: ~100 KB/s with standard dashboard
- **Heavy**: ~1 MB/s with many real-time widgets

Actual usage depends on update frequency and data volume.

### Does it work offline?

Yes! OnBoardTwin_Darkness can operate offline for:
- Local device monitoring
- Viewing historical data
- Using cached interface

Some features requiring internet connectivity:
- Email/SMS notifications
- Cloud backups
- Software updates

---

## Integration and Compatibility

### Can I integrate with existing systems?

Yes! OnBoardTwin_Darkness integrates via:
- **REST API**: For custom applications
- **Webhooks**: For event-driven integration
- **MQTT**: For IoT ecosystems
- **Databases**: Direct database connections
- **Plugins**: Custom integration modules

### Is there a plugin system?

Yes, OnBoardTwin_Darkness supports plugins for:
- Custom data sources
- Custom visualizations
- Custom authentication methods
- Custom notification channels

Plugin development documentation is available for developers.

### Can I use it with my existing monitoring tools?

Yes! OnBoardTwin_Darkness can:
- Import data from other tools via API
- Export data to other systems
- Coexist with existing monitoring infrastructure
- Serve as a unified dashboard for multiple systems

### Does it work with cloud platforms?

Yes, OnBoardTwin_Darkness can be deployed on:
- **AWS**: EC2, ECS, Fargate
- **Azure**: VM, Container Instances, AKS
- **Google Cloud**: Compute Engine, Cloud Run, GKE
- **DigitalOcean**: Droplets, App Platform
- Any platform supporting Docker

See [Installation Guide - Cloud Deployment](INSTALLATION.md#method-3-cloud-deployment) for details.

### Is there a Docker Compose example?

Yes! See [Installation Guide - Docker Compose Setup](INSTALLATION.md#docker-compose-setup) for a complete example with:
- Application container
- Database configuration
- Volume management
- Network setup
- Health checks

---

## Licensing and Support

### What license is OnBoardTwin_Darkness under?

Apache License 2.0 - a permissive open-source license that allows:
- Commercial use
- Modification
- Distribution
- Private use

See [LICENSE](../LICENSE) for complete terms.

### Is commercial support available?

Contact b3zControls for commercial support options:
- Email: support@b3zcontrols.com
- Priority support plans
- Custom development
- Training services
- Consulting

### How do I report bugs?

1. Check [existing issues](https://github.com/b3zControls/OnBoardTwin_Darkness/issues)
2. If not reported, create a new issue with:
   - Detailed description
   - Steps to reproduce
   - System information
   - Screenshots/logs
   - Expected vs actual behavior

### How can I contribute?

We welcome contributions! See [CONTRIBUTING.md](../CONTRIBUTING.md) for:
- Code contributions
- Documentation improvements
- Bug reports
- Feature requests
- Translations

### Where can I get help?

Multiple support channels:
- **Documentation**: Start with [User Guide](USER_GUIDE.md)
- **FAQ**: This document
- **Troubleshooting**: [Troubleshooting Guide](TROUBLESHOOTING.md)
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Community support
- **Email**: support@b3zcontrols.com

### How do I request a feature?

1. Check [GitHub Issues](https://github.com/b3zControls/OnBoardTwin_Darkness/issues) for existing requests
2. If not found, create a new issue with tag "enhancement"
3. Describe the feature, use case, and benefits
4. Participate in discussion
5. Consider contributing code if you can!

### Is training available?

Training options:
- **Self-paced**: Complete documentation and tutorials
- **Video tutorials**: Available on project website
- **Webinars**: Regular community webinars
- **Custom training**: Contact for enterprise training

### What's the roadmap for future releases?

Check the [GitHub Projects](https://github.com/b3zControls/OnBoardTwin_Darkness/projects) page for:
- Upcoming features
- Planned improvements
- Known issues
- Release timeline

---

## Still Have Questions?

If your question isn't answered here:

1. Check the comprehensive [User Guide](USER_GUIDE.md)
2. Review the [Troubleshooting Guide](TROUBLESHOOTING.md)
3. Search [GitHub Issues](https://github.com/b3zControls/OnBoardTwin_Darkness/issues)
4. Ask in [GitHub Discussions](https://github.com/b3zControls/OnBoardTwin_Darkness/discussions)
5. Contact support at support@b3zcontrols.com

We're here to help!

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Maintained by**: b3zControls Documentation Team
