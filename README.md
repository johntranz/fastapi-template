# FastAPI Template

A modern FastAPI template project using `uv` for fast dependency management.

## 🚀 Features

- **FastAPI** - Modern, fast web framework for building APIs
- **uv** - Ultra-fast Python package installer and resolver
- **Python 3.10+** - Modern Python version support
- **Clean Structure** - Organized project layout
- **Development Ready** - Pre-configured for immediate development

## 📁 Project Structure

```
fastapi-template/
├── main.py              # Main FastAPI application
├── pyproject.toml       # Project configuration and dependencies
├── .python-version      # Python version specification
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## 🛠️ Installation

### Prerequisites

- Python 3.10 or higher
- [uv](https://github.com/astral-sh/uv) package manager

### Install uv

If you don't have `uv` installed, install it first:

**On macOS and Linux:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**On Windows:**

```bash
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Or with pip:**

```bash
pip install uv
```

### Setup Project

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd fastapi-template
   ```

2. **Install dependencies with uv**

   ```bash
   uv sync
   ```

3. **Activate the virtual environment**

   ```bash
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

4. **Run the application**
   ```bash
   uv run uvicorn main:app --reload
   ```

## 🚀 Quick Start

### Add Dependencies

To add new dependencies to your project:

```bash
# Add a dependency
uv add fastapi uvicorn

# Add a development dependency
uv add --dev pytest ruff

# Add a specific version
uv add "fastapi>=0.100.0"
```

### Run Commands

```bash
# Run the application
uv run uvicorn main:app --reload

# Run tests
uv run pytest

# Run any Python script
uv run python script.py
```

### Update Dependencies

```bash
# Update all dependencies
uv sync --upgrade

# Update specific dependency
uv add "package-name@latest"
```

## 📚 Development

### Available Commands

- `uv sync` - Install dependencies and sync virtual environment
- `uv add <package>` - Add a new dependency
- `uv remove <package>` - Remove a dependency
- `uv run <command>` - Run a command in the virtual environment
- `uv lock` - Generate lock file
- `uv export` - Export requirements.txt

### Virtual Environment

uv automatically manages a virtual environment for your project. The virtual environment is located in `.venv/` and is automatically activated when using `uv run`.

### Lock File

uv generates a `uv.lock` file that locks all dependencies to specific versions for reproducible builds. This file should be committed to version control.

## 🔧 Configuration

The project is configured through `pyproject.toml`:

- **Dependencies** - Listed in the `dependencies` array
- **Development Dependencies** - Listed in the `[project.optional-dependencies]` section
- **Python Version** - Specified in `requires-python`
- **Project Metadata** - Name, version, description, etc.

## 🐳 Docker Support

To add Docker support, create a `Dockerfile`:

```dockerfile
FROM python:3.10-slim

# Install uv
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

# Set work directory
WORKDIR /app

# Copy project files
COPY pyproject.toml uv.lock ./

# Install dependencies
RUN uv sync --frozen

# Copy source code
COPY . .

# Run the application
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests: `uv run pytest`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

If you encounter any issues:

1. Check the [uv documentation](https://github.com/astral-sh/uv)
2. Review the [FastAPI documentation](https://fastapi.tiangolo.com/)
3. Create an issue with detailed information

## 🙏 Acknowledgments

- [FastAPI](https://fastapi.tiangolo.com/) - The web framework
- [uv](https://github.com/astral-sh/uv) - Ultra-fast Python package manager
