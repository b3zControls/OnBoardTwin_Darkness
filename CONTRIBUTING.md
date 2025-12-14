# Contributing to OnBoardTwin_Darkness

Thank you for your interest in contributing to OnBoardTwin_Darkness! This document provides guidelines and information for contributors.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [How to Contribute](#how-to-contribute)
4. [Development Setup](#development-setup)
5. [Coding Standards](#coding-standards)
6. [Testing Guidelines](#testing-guidelines)
7. [Documentation](#documentation)
8. [Pull Request Process](#pull-request-process)
9. [Community](#community)

---

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive environment for all contributors, regardless of experience level, gender, gender identity and expression, sexual orientation, disability, personal appearance, body size, race, ethnicity, age, religion, or nationality.

### Expected Behavior

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

### Unacceptable Behavior

- Harassment, trolling, or discriminatory comments
- Personal or political attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct that could reasonably be considered inappropriate

### Enforcement

Instances of unacceptable behavior may be reported to the project maintainers at conduct@b3zcontrols.com. All complaints will be reviewed and investigated promptly and fairly.

---

## Getting Started

### Ways to Contribute

There are many ways to contribute to OnBoardTwin_Darkness:

1. **Report Bugs**: Help us identify and fix issues
2. **Suggest Features**: Share ideas for new functionality
3. **Write Code**: Implement features or fix bugs
4. **Improve Documentation**: Enhance guides, tutorials, and API docs
5. **Help Others**: Answer questions in discussions and issues
6. **Create Examples**: Build sample applications and tutorials
7. **Translate**: Help make OnBoardTwin_Darkness accessible in more languages

### First Time Contributors

Look for issues labeled `good first issue` or `help wanted`:
- [Good First Issues](https://github.com/b3zControls/OnBoardTwin_Darkness/labels/good%20first%20issue)
- [Help Wanted](https://github.com/b3zControls/OnBoardTwin_Darkness/labels/help%20wanted)

---

## How to Contribute

### Reporting Bugs

Before creating a bug report, please:

1. **Search existing issues** to avoid duplicates
2. **Check the troubleshooting guide** - the issue might already be addressed
3. **Test with the latest version** - the bug may already be fixed

**When creating a bug report, include:**

- **Clear title**: Concise description of the issue
- **Environment**: OS, browser, OnBoardTwin version
- **Steps to reproduce**: Detailed step-by-step instructions
- **Expected behavior**: What should happen
- **Actual behavior**: What actually happens
- **Screenshots**: If applicable
- **Logs**: Relevant error messages or log excerpts
- **Additional context**: Any other relevant information

**Bug Report Template:**

```markdown
**Environment:**
- OS: [e.g., Ubuntu 22.04]
- OnBoardTwin Version: [e.g., 1.0.0]
- Browser: [e.g., Chrome 120]

**Describe the bug:**
A clear description of what the bug is.

**To Reproduce:**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected behavior:**
What you expected to happen.

**Screenshots:**
If applicable, add screenshots.

**Logs:**
```
Paste relevant log excerpts here
```

**Additional context:**
Add any other context about the problem.
```

### Suggesting Features

Feature suggestions are welcome! Before suggesting:

1. **Search existing issues** for similar suggestions
2. **Consider the scope**: Does it fit OnBoardTwin's purpose?
3. **Think about users**: Who benefits and how?

**Feature Request Template:**

```markdown
**Is your feature request related to a problem?**
A clear description of the problem. Ex. I'm always frustrated when [...]

**Describe the solution you'd like:**
A clear description of what you want to happen.

**Describe alternatives you've considered:**
Other solutions or features you've considered.

**Use cases:**
Specific scenarios where this feature would be useful.

**Additional context:**
Screenshots, mockups, or examples from other projects.
```

---

## Development Setup

### Prerequisites

- **Git**: Version control
- **Node.js**: 16.x or later (if frontend development)
- **Python**: 3.8+ or Go 1.18+ (depending on backend)
- **Docker**: For containerized development (optional)
- **Code Editor**: VS Code, Sublime, or your preference

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/OnBoardTwin_Darkness.git
   cd OnBoardTwin_Darkness
   ```

3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/b3zControls/OnBoardTwin_Darkness.git
   ```

### Install Dependencies

```bash
# Install project dependencies
npm install
# or
pip install -r requirements.txt
# or
go mod download
```

### Configure Development Environment

1. **Copy example configuration**:
   ```bash
   cp config.example.yml config.yml
   ```

2. **Edit configuration** for local development:
   ```yaml
   server:
     host: localhost
     port: 8080
   
   database:
     type: sqlite
     path: ./dev-data.db
   
   logging:
     level: debug
   ```

3. **Initialize database**:
   ```bash
   npm run db:init
   # or
   python manage.py db init
   ```

### Run Development Server

```bash
# Start the development server
npm run dev
# or
python manage.py runserver
# or
go run main.go

# Access at http://localhost:8080
```

### Run with Docker

```bash
# Build development image
docker build -t onboardtwin-dev .

# Run container
docker run -d -p 8080:8080 -v $(pwd):/app onboardtwin-dev

# View logs
docker logs -f onboardtwin-dev
```

---

## Coding Standards

### General Principles

- **Write clear, readable code**: Code is read more than written
- **Keep it simple**: Avoid unnecessary complexity
- **Be consistent**: Follow existing patterns and conventions
- **Document your code**: Explain why, not just what
- **Test your code**: Write tests for new functionality

### Language-Specific Standards

#### JavaScript/TypeScript

- Follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use ES6+ features
- Prefer `const` over `let`, avoid `var`
- Use meaningful variable names
- Maximum line length: 100 characters

```javascript
// Good
const MAX_RETRY_ATTEMPTS = 3;

async function fetchDataFromDevice(deviceId) {
  try {
    const response = await api.get(`/devices/${deviceId}/data`);
    return response.data;
  } catch (error) {
    logger.error(`Failed to fetch data for device ${deviceId}:`, error);
    throw error;
  }
}

// Bad
var x = 3;
function getData(id) {
  return api.get('/devices/' + id + '/data').then(r => r.data);
}
```

#### Python

- Follow [PEP 8 Style Guide](https://peps.python.org/pep-0008/)
- Use type hints where appropriate
- Maximum line length: 100 characters
- Use docstrings for functions and classes

```python
# Good
from typing import List, Optional

def fetch_device_data(device_id: str, metrics: List[str]) -> Optional[dict]:
    """
    Fetch data for specified metrics from a device.
    
    Args:
        device_id: Unique identifier for the device
        metrics: List of metric names to fetch
        
    Returns:
        Dictionary containing metric data, or None if device not found
    """
    try:
        response = api.get(f"/devices/{device_id}/data", params={"metrics": metrics})
        return response.json()
    except DeviceNotFoundError:
        logger.warning(f"Device {device_id} not found")
        return None
```

#### Go

- Follow [Effective Go](https://golang.org/doc/effective_go.html)
- Use `gofmt` to format code
- Use meaningful package and variable names
- Handle errors explicitly

```go
// Good
func FetchDeviceData(deviceID string) (*DeviceData, error) {
    resp, err := api.Get(fmt.Sprintf("/devices/%s/data", deviceID))
    if err != nil {
        return nil, fmt.Errorf("failed to fetch device data: %w", err)
    }
    defer resp.Body.Close()
    
    var data DeviceData
    if err := json.NewDecoder(resp.Body).Decode(&data); err != nil {
        return nil, fmt.Errorf("failed to decode response: %w", err)
    }
    
    return &data, nil
}
```

### Code Organization

- **Keep functions small**: One function, one purpose
- **Use meaningful names**: Variables, functions, classes
- **Organize imports**: Standard library, third-party, local
- **Avoid deep nesting**: Max 3-4 levels
- **Comment complex logic**: Explain the why, not the what

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**

```
feat(dashboard): add widget for system metrics

Implement a new widget type that displays CPU, memory, and disk usage.
The widget auto-refreshes every 5 seconds and supports customizable thresholds.

Closes #123
```

```
fix(connections): handle connection timeout correctly

Previously, connection timeouts were not properly detected, leading to
hung connections. Now we properly handle timeout errors and retry.

Fixes #456
```

---

## Testing Guidelines

### Test Requirements

- **All new features** must include tests
- **Bug fixes** should include regression tests
- **Aim for high coverage**: Target 80%+ code coverage
- **Test edge cases**: Not just happy paths

### Running Tests

```bash
# Run all tests
npm test
# or
python -m pytest
# or
go test ./...

# Run specific test file
npm test tests/connections.test.js
pytest tests/test_connections.py
go test ./pkg/connections

# Run with coverage
npm run test:coverage
pytest --cov=src tests/
go test -cover ./...

# Run integration tests
npm run test:integration
pytest tests/integration/
```

### Writing Tests

#### Unit Tests

```javascript
// JavaScript/Jest example
describe('ConnectionManager', () => {
  let manager;
  
  beforeEach(() => {
    manager = new ConnectionManager();
  });
  
  test('should create new connection', async () => {
    const config = {
      name: 'Test Device',
      type: 'mqtt',
      host: '192.168.1.100'
    };
    
    const connection = await manager.create(config);
    
    expect(connection.id).toBeDefined();
    expect(connection.name).toBe('Test Device');
    expect(connection.status).toBe('connecting');
  });
  
  test('should handle connection failure', async () => {
    const config = {
      name: 'Invalid Device',
      type: 'mqtt',
      host: 'invalid.host'
    };
    
    await expect(manager.create(config)).rejects.toThrow('Connection failed');
  });
});
```

```python
# Python/pytest example
import pytest
from src.connection_manager import ConnectionManager

class TestConnectionManager:
    def setup_method(self):
        self.manager = ConnectionManager()
    
    def test_create_connection(self):
        config = {
            'name': 'Test Device',
            'type': 'mqtt',
            'host': '192.168.1.100'
        }
        
        connection = self.manager.create(config)
        
        assert connection.id is not None
        assert connection.name == 'Test Device'
        assert connection.status == 'connecting'
    
    def test_connection_failure(self):
        config = {
            'name': 'Invalid Device',
            'type': 'mqtt',
            'host': 'invalid.host'
        }
        
        with pytest.raises(ConnectionError):
            self.manager.create(config)
```

#### Integration Tests

Test interactions between components:

```javascript
describe('Dashboard Integration', () => {
  test('should display data from connected device', async () => {
    // Setup: Create connection
    const connection = await createTestConnection();
    
    // Setup: Create dashboard with widget
    const dashboard = await createDashboard({
      widgets: [{
        type: 'chart',
        source: connection.id,
        metric: 'temperature'
      }]
    });
    
    // Action: Send test data
    await sendTestData(connection.id, { temperature: 25.5 });
    
    // Assert: Data appears in widget
    const widgetData = await getWidgetData(dashboard.widgets[0].id);
    expect(widgetData.latest.value).toBe(25.5);
    
    // Cleanup
    await deleteConnection(connection.id);
    await deleteDashboard(dashboard.id);
  });
});
```

---

## Documentation

### Documentation Standards

- **Keep docs up-to-date**: Update docs with code changes
- **Write clearly**: Use simple, concise language
- **Include examples**: Show, don't just tell
- **Add screenshots**: Visual aids help understanding
- **Link related docs**: Help users find related information

### Documentation Types

1. **Code Comments**: Explain complex logic
2. **API Documentation**: Document all public APIs
3. **User Guides**: Step-by-step instructions
4. **Tutorials**: Learning-focused content
5. **Reference**: Complete feature documentation

### Writing Documentation

**Good documentation:**

```markdown
## Connecting to a Device

To connect OnBoardTwin_Darkness to your device:

1. Navigate to **Connections** in the sidebar
2. Click the **Add Connection** button
3. Fill in the connection details:
   - **Name**: A friendly name for your device (e.g., "Pump Station 1")
   - **Type**: Select the connection protocol (MQTT, HTTP, etc.)
   - **Host**: Enter the IP address or hostname (e.g., "192.168.1.100")
   - **Port**: Enter the connection port (e.g., 1883 for MQTT)
4. Click **Test Connection** to verify connectivity
5. Click **Save** to add the connection

![Add Connection Dialog](images/add-connection.png)

**Troubleshooting:** If the connection test fails, verify that:
- The device is powered on and accessible
- The IP address and port are correct
- Your firewall allows the connection
```

---

## Pull Request Process

### Before Submitting

1. **Sync with upstream**:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Run tests**:
   ```bash
   npm test
   ```

3. **Run linter**:
   ```bash
   npm run lint
   ```

4. **Update documentation**: If needed

5. **Commit changes**: Following commit message guidelines

### Creating a Pull Request

1. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Open PR on GitHub**: Against the `main` branch

3. **Fill in PR template**:
   - Description of changes
   - Related issues
   - Testing performed
   - Screenshots (if UI changes)
   - Breaking changes (if any)

4. **Request review**: From maintainers

### PR Template

```markdown
## Description
Brief description of the changes in this PR.

## Related Issues
Closes #123
Relates to #456

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Testing Performed
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] No new warnings or errors

Describe specific testing performed...

## Screenshots
If applicable, add screenshots of UI changes.

## Checklist
- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
```

### Review Process

1. **Automated checks**: Must pass CI/CD
2. **Code review**: At least one approval required
3. **Address feedback**: Make requested changes
4. **Final approval**: Maintainer approves
5. **Merge**: Maintainer merges PR

### After Merge

- Your changes will be included in the next release
- You'll be added to the contributors list
- Thank you for your contribution! 🎉

---

## Community

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Questions and community support
- **Email**: maintainers@b3zcontrols.com

### Getting Help

If you need help with your contribution:
1. Check existing documentation
2. Search GitHub issues and discussions
3. Ask in GitHub Discussions
4. Contact maintainers

### Recognition

Contributors are recognized in:
- README contributors section
- Release notes
- Project website (coming soon)

---

## License

By contributing to OnBoardTwin_Darkness, you agree that your contributions will be licensed under the Apache License 2.0.

---

## Questions?

If you have questions about contributing, please:
- Open a GitHub Discussion
- Email: maintainers@b3zcontrols.com

Thank you for contributing to OnBoardTwin_Darkness! 🚀

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Maintained by**: b3zControls Documentation Team
