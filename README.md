# Weekly Work - Python Homework Assignments

This repository contains all weekly Python homework assignments consolidated into a single repository. Each subdirectory represents a separate weekly assignment with its own codebase, tests, and documentation.

## Repository Structure

```
weekly-work/
├── qr_code_api/              # QR Code API project
├── Advanced-Python-Calculator/  # Advanced calculator with plugins
├── docker_dem/               # Docker demonstration project
├── log_and_env/              # Logging and environment configuration
├── Homework-2/               # Second homework assignment
└── README.md                 # This file
```

## Projects

### 1. qr_code_api
A QR code generation API with Docker support.
- **Technologies**: Python, Docker, Flask
- **Features**: QR code generation, API endpoints, logging configuration
- **Location**: `./qr_code_api/`

### 2. Advanced-Python-Calculator
An advanced calculator implementation with plugin support.
- **Technologies**: Python, pytest
- **Features**: Calculator operations, plugin architecture, testing
- **Location**: `./Advanced-Python-Calculator/`

### 3. docker_dem
Docker demonstration project.
- **Technologies**: Python, Docker
- **Features**: Basic Docker setup, containerization examples
- **Location**: `./docker_dem/`

### 4. log_and_env
Logging and environment configuration project.
- **Technologies**: Python, logging, environment variables
- **Features**: Advanced logging setup, environment management
- **Location**: `./log_and_env/`

### 5. Homework-2
Second homework assignment.
- **Technologies**: Python, pytest
- **Features**: Calculator implementation, plugin system
- **Location**: `./Homework-2/`

## How to Use

Each project is self-contained and can be run independently. Navigate to the specific project directory and follow the instructions in that project's README file.

```bash
# Navigate to a specific project
cd weekly-work/qr_code_api

# Follow the project-specific instructions
# (see individual project README files)
```

## Setup

Each project may have its own dependencies. Check the `requirements.txt` file in each project directory for specific dependencies.

```bash
# Example: Install dependencies for a specific project
cd weekly-work/qr_code_api
pip install -r requirements.txt
```

## Testing

Most projects include test suites. Run tests using pytest:

```bash
# Navigate to the project directory
cd weekly-work/[project-name]

# Run tests
pytest
```

## Docker Support

Some projects include Docker support. Check for `Dockerfile` and `docker-compose.yml` files in the project directories.

```bash
# Example: Build and run with Docker
cd weekly-work/qr_code_api
docker-compose up
```

## Contributing

This is a consolidated repository of weekly assignments. Each project should be maintained separately within its own directory.

## License

Each project may have its own license. Check individual project directories for license information.
