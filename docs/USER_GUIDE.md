# OnBoardTwin_Darkness User Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [User Interface Overview](#user-interface-overview)
4. [Core Features](#core-features)
5. [Advanced Operations](#advanced-operations)
6. [Customization](#customization)
7. [Best Practices](#best-practices)
8. [Keyboard Shortcuts](#keyboard-shortcuts)

## Introduction

Welcome to OnBoardTwin_Darkness! This comprehensive guide will help you understand and utilize all features of the system. OnBoardTwin_Darkness is designed to provide real-time monitoring and control capabilities with a focus on usability in low-light environments.

### Who Should Use This Guide

- System operators and administrators
- Maintenance personnel
- Engineers and technical staff
- Anyone responsible for monitoring and control operations

## Getting Started

### First Launch

When you first launch OnBoardTwin_Darkness, you'll be greeted with the login screen:

![Login Screen](images/login-screen.png)
*Figure 1: Login screen with dark theme*

**Steps to get started:**

1. **Login Credentials**
   - Enter your username in the "Username" field
   - Enter your password in the "Password" field
   - Optional: Check "Remember me" to save your session
   - Click "Login" to proceed

2. **Initial Setup Wizard**
   
   After your first login, you'll see the setup wizard:
   
   ![Setup Wizard](images/setup-wizard.png)
   *Figure 2: Initial setup wizard*
   
   - **Step 1**: Choose your preferred theme (Dark, Light, or Auto)
   - **Step 2**: Configure notification preferences
   - **Step 3**: Set up your default dashboard layout
   - **Step 4**: Connect to your first data source

3. **Dashboard Overview**
   
   Once setup is complete, you'll see the main dashboard:
   
   ![Main Dashboard](images/dashboard-overview.png)
   *Figure 3: Main dashboard with default widgets*

## User Interface Overview

### Main Navigation

The interface is organized into several key areas:

![UI Layout](images/ui-layout-annotated.png)
*Figure 4: Annotated user interface layout*

1. **Top Navigation Bar**
   - Logo and application name (left)
   - Search bar (center)
   - User menu and settings (right)

2. **Side Navigation Panel**
   - Dashboard
   - Monitoring
   - Connections
   - Analytics
   - Settings
   - Help

3. **Main Content Area**
   - Dynamic content based on selected section
   - Widget-based layout
   - Customizable arrangement

4. **Status Bar** (bottom)
   - Connection status
   - System health indicators
   - Last update timestamp

### Dashboard Widgets

OnBoardTwin_Darkness uses a widget-based system for maximum flexibility:

![Widget Types](images/widget-types.png)
*Figure 5: Available widget types*

**Available Widgets:**
- **Status Monitor**: Real-time system status display
- **Data Graph**: Time-series data visualization
- **Alert Panel**: Active alerts and warnings
- **Connection Status**: Device connection overview
- **Performance Metrics**: System performance indicators
- **Log Viewer**: Recent log entries
- **Control Panel**: Quick action controls
- **Custom Widget**: Create your own widget types

## Core Features

### 1. Real-Time Monitoring

The monitoring interface provides comprehensive real-time data visualization:

![Monitoring View](images/monitoring-detailed.png)
*Figure 6: Real-time monitoring interface*

**Using the Monitoring View:**

1. **Select Data Sources**
   - Click on "Add Data Source" button
   - Choose from available sources in the dropdown
   - Configure update frequency (1s, 5s, 10s, 30s, 1m)

2. **Customize Display**
   - Right-click on any graph to access options
   - Choose graph type: Line, Bar, Area, or Scatter
   - Adjust time range: Last hour, 6 hours, 24 hours, or custom
   - Set Y-axis scale: Auto, Linear, or Logarithmic

3. **Data Analysis**
   - Hover over any data point to see exact values
   - Click and drag to zoom into specific time ranges
   - Double-click to reset zoom
   - Use the legend to toggle series visibility

### 2. Alert Management

The alert system keeps you informed of important events:

![Alert System](images/alert-system.png)
*Figure 7: Alert management interface*

**Alert Priority Levels:**
- 🔴 **Critical**: Immediate attention required
- 🟠 **High**: Important, should be addressed soon
- 🟡 **Medium**: Notable, address when convenient
- 🟢 **Low**: Informational
- 🔵 **Info**: Status updates and notifications

**Managing Alerts:**

1. **Viewing Alerts**
   - Click the bell icon (🔔) in the top navigation
   - Filter by priority, status, or date
   - Sort by time, priority, or category

2. **Acknowledging Alerts**
   - Click on an alert to view details
   - Click "Acknowledge" to mark as seen
   - Add optional notes for documentation
   - Alerts remain in history for audit purposes

3. **Configuring Alert Rules**
   - Navigate to Settings → Alerts
   - Click "Add New Rule"
   - Define trigger conditions
   - Set notification methods (email, SMS, in-app)
   - Test the rule before saving

   ![Alert Configuration](images/alert-configuration.png)
   *Figure 8: Alert rule configuration*

### 3. Connection Management

Manage connections to your physical systems:

![Connection Manager](images/connection-manager.png)
*Figure 9: Connection management interface*

**Adding a New Connection:**

1. Click "Connections" in the side navigation
2. Click the "Add Connection" button
3. Fill in the connection details:
   - **Name**: Friendly name for the connection
   - **Type**: Protocol type (HTTP, MQTT, WebSocket, etc.)
   - **Host**: IP address or hostname
   - **Port**: Connection port
   - **Credentials**: Username/password or API key
4. Click "Test Connection" to verify
5. Click "Save" to add the connection

**Connection Status Indicators:**
- 🟢 **Connected**: Active and receiving data
- 🟡 **Connecting**: Attempting to establish connection
- 🔴 **Disconnected**: Connection lost or unavailable
- ⚪ **Disabled**: Manually disabled by user

### 4. Data Export and Reporting

Export data for analysis or compliance:

![Export Interface](images/export-interface.png)
*Figure 10: Data export interface*

**Exporting Data:**

1. Navigate to Analytics → Export
2. Select date range
3. Choose data sources to include
4. Select export format:
   - CSV (Comma-separated values)
   - JSON (JavaScript Object Notation)
   - Excel (XLSX)
   - PDF Report
5. Click "Generate Export"
6. Download the generated file

**Scheduled Reports:**

Set up automatic report generation:

1. Go to Settings → Reports
2. Click "New Scheduled Report"
3. Configure:
   - Report name and description
   - Data sources to include
   - Schedule (daily, weekly, monthly)
   - Delivery method (email, FTP, local storage)
4. Save the configuration

## Advanced Operations

### Multi-Device Synchronization

OnBoardTwin_Darkness supports viewing the same workspace across multiple devices:

![Multi-Device Sync](images/multi-device-sync.png)
*Figure 11: Multi-device synchronization*

**Setup Steps:**

1. Enable sync in Settings → Preferences → Sync
2. Login with the same credentials on other devices
3. Your dashboard layout, preferences, and connections will automatically sync
4. Changes made on one device appear on others within seconds

### Custom Dashboard Layouts

Create multiple dashboard layouts for different scenarios:

![Layout Editor](images/layout-editor.png)
*Figure 12: Dashboard layout editor*

**Creating a Custom Layout:**

1. Click "Edit Layout" button (pencil icon)
2. Enter edit mode
3. Drag widgets to rearrange
4. Resize widgets by dragging corners
5. Add new widgets from the sidebar
6. Remove widgets by clicking the X icon
7. Save your layout with a descriptive name
8. Switch between layouts using the dropdown menu

**Layout Templates:**

Pre-configured layouts for common scenarios:
- **Operations**: Focus on real-time monitoring
- **Maintenance**: System diagnostics and logs
- **Analytics**: Data analysis and trends
- **Executive**: High-level overview and KPIs

### Advanced Filtering and Search

Find specific data quickly:

![Advanced Search](images/advanced-search.png)
*Figure 13: Advanced search interface*

**Search Capabilities:**

- **Full-text search**: Search across all data fields
- **Date range filtering**: Specify exact time periods
- **Regex support**: Use regular expressions for complex patterns
- **Saved searches**: Save frequently used search criteria
- **Boolean operators**: AND, OR, NOT for complex queries

**Example Searches:**
```
status:critical AND device:"pump-01"
temperature > 75 OR pressure < 30
event_type:alert NOT acknowledged:true
```

## Customization

### Theme Customization

Personalize the appearance:

![Theme Settings](images/theme-settings.png)
*Figure 14: Theme customization options*

**Available Themes:**
- **Darkness** (Default): Optimized for low-light, high contrast
- **Dark**: Standard dark theme
- **Light**: High brightness theme for well-lit environments
- **Auto**: Switches based on time of day

**Custom Colors:**
- Accent color
- Background colors
- Text colors
- Chart colors
- Alert colors

### Widget Configuration

Customize individual widgets:

![Widget Settings](images/widget-settings.png)
*Figure 15: Widget configuration panel*

**Common Widget Settings:**
- Title and description
- Update frequency
- Data source selection
- Display format
- Size and position
- Color scheme

### Notification Preferences

Control how and when you receive notifications:

![Notification Settings](images/notification-settings.png)
*Figure 16: Notification preferences*

**Notification Channels:**
- In-app notifications
- Email notifications
- SMS alerts (requires configuration)
- Desktop notifications (browser permission required)
- Mobile push notifications (mobile app)

**Notification Rules:**
- Set quiet hours (e.g., 10 PM - 6 AM)
- Configure priority thresholds
- Group similar notifications
- Set notification frequency limits

## Best Practices

### 1. Dashboard Organization

**Recommendations:**
- Group related widgets together
- Place critical information in the top-left (primary viewing area)
- Use consistent color coding across widgets
- Keep dashboards focused on specific tasks
- Create separate dashboards for different roles

### 2. Alert Configuration

**Tips for Effective Alerts:**
- Set appropriate thresholds to avoid alert fatigue
- Use escalation policies for critical alerts
- Include context in alert messages
- Test alerts before deploying
- Review and tune alert rules regularly
- Document the purpose of each alert rule

### 3. Performance Optimization

**For Best Performance:**
- Limit the number of active widgets (recommended: 6-8 per dashboard)
- Adjust update frequencies based on actual needs
- Archive old data regularly
- Use appropriate time ranges for queries
- Close unused connections

### 4. Security Best Practices

**Keep Your System Secure:**
- Change default passwords immediately
- Use strong, unique passwords
- Enable two-factor authentication
- Review access logs regularly
- Keep the software updated
- Limit access based on roles
- Use encrypted connections (HTTPS, SSL/TLS)

## Keyboard Shortcuts

Increase productivity with keyboard shortcuts:

### Global Shortcuts
- `Ctrl/Cmd + K`: Open quick search
- `Ctrl/Cmd + ,`: Open settings
- `Ctrl/Cmd + /`: Show keyboard shortcuts
- `Esc`: Close modal/dialog
- `F11`: Toggle fullscreen

### Navigation
- `Ctrl/Cmd + 1-9`: Switch to dashboard 1-9
- `Alt + ←`: Go back
- `Alt + →`: Go forward
- `Ctrl/Cmd + R`: Refresh current view

### Dashboard Editing
- `Ctrl/Cmd + E`: Enter/exit edit mode
- `Ctrl/Cmd + S`: Save layout
- `Del`: Remove selected widget
- `Ctrl/Cmd + Z`: Undo last change
- `Ctrl/Cmd + Shift + Z`: Redo

### Data Operations
- `Ctrl/Cmd + F`: Find/filter data
- `Ctrl/Cmd + C`: Copy selected data
- `Ctrl/Cmd + E`: Export current view

### Alerts
- `Ctrl/Cmd + A`: Acknowledge selected alert
- `Ctrl/Cmd + Shift + A`: Acknowledge all visible alerts

## Troubleshooting

For common issues and solutions, see the [Troubleshooting Guide](TROUBLESHOOTING.md).

For additional help, consult the [FAQ](FAQ.md) or contact support.

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Maintained by**: b3zControls Documentation Team
