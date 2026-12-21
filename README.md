# MCP-AI2SQL

> **Looking for AI2SQL inside Claude or ChatGPT?** Use the hosted AI2SQL connector instead of this repository:
> **[Connect Claude or ChatGPT to your database](https://ai2sql.io/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_quickstart&utm_content=readme)**.
> It reads your real schema and runs read-only queries on PostgreSQL, MySQL and SQL Server.
> You need an AI2SQL account (free to start) and, for your own data, a database AI2SQL can reach with a read-only user.
> To try it without a database, ask Claude or ChatGPT with the connector on: *"Using AI2SQL's demo shop, who is our top customer by paid revenue? Leave out cancelled and refunded orders."*

## What this repository is

This repository is a small **local example** from April 2025: a FastMCP server for Cursor IDE whose single tool, `generate_sql`, builds SQL from fixed templates (keywords such as "find", "create table", "insert"). It does not use AI, does not connect to a database and does not call AI2SQL. It is kept as a starting point for people learning MCP; it is not the AI2SQL product and does not have its features.

## Features (local example)

- **Template SQL**: Builds simple SELECT, CREATE TABLE, INSERT, UPDATE, DELETE and DROP TABLE statements from keywords in the request
- **FastMCP Server**: Runs locally over stdio
- **Cursor Integration**: Configured through `~/.cursor/mcp.json` (see below)

## Prerequisites

- Python 3.10 or higher
- UV package manager 
- Dependencies listed in `pyproject.toml`
- Cursor IDE

## Installation

### Using UV Package Manager (Recommended)

1. Create a new project
```bash
uv init mcp-ai2sql
cd mcp-ai2sql
```

2. Create and activate virtual environment
```bash
# Create virtual env
uv venv

# Activate for macOS/Linux
source .venv/bin/activate

# Activate for Windows
.venv\Scripts\activate
```

3. Install dependencies
```bash
uv add "mcp[cli]" dotenv
```

### Alternative Installation Method

1. Clone this repository
```bash
git clone https://github.com/mergisi/mcp-ai2sql.git
cd mcp-ai2sql
```

2. Set up a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies
```bash
pip install -e .
```

## Usage

Run the MCP server:

```bash
python main.py
```

### Cursor IDE Integration

To use MCP-AI2SQL with Cursor IDE, configure the MCP server in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mcp-ai2sql": {
      "command": "/path/to/your/python/uv",
      "args": [
        "--directory",
        "/path/to/mcp-ai2sql",
        "run",
        "main.py"
      ]
    }
  }
}
```

Replace the paths with your actual Python/UV path and project directory.

### Claude and ChatGPT

This local server is meant for Cursor. To use AI2SQL in Claude or ChatGPT, add the hosted connector from the [setup page](https://ai2sql.io/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_quickstart&utm_content=readme_claude) instead.

### Available Tools

#### SQL Generator Tool

Generate SQL queries from natural language:

```python
generate_sql(
    request="find all users", 
    table_name="users", 
    columns="id, name, email"
)
```

Supports various SQL operations:
- SELECT queries
- CREATE TABLE statements
- INSERT statements
- UPDATE statements
- DELETE statements
- DROP TABLE statements

## Environment Variables

Create a `.env` file in the root directory with the following variables:
```
# Add any environment variables needed here
```

## Project Structure

- `main.py` - Main server implementation with tool definitions
- `pyproject.toml` - Project configuration and dependencies

## License

MIT License

Copyright (c) 2023 Mustafa Ergisi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Contributing

Contributions are welcome! Here's how you can contribute to MCP-AI2SQL:

1. **Fork the repository**: Create your own fork of the project on GitHub
2. **Create a branch**: Make your changes in a new branch
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit your changes**: Make sure to write clear, concise commit messages
   ```bash
   git commit -m "Add feature: brief description of changes"
   ```
4. **Push to your branch**: Upload your changes to GitHub
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Submit a pull request**: Create a PR from your branch to the main repository

### Development Guidelines

- Follow PEP 8 style guidelines for Python code
- Write tests for new features
- Update documentation when implementing new features
- Add docstrings to functions and classes

### Reporting Issues

If you find a bug or have a feature request, please create an issue on the GitHub repository. Include:

- A clear, descriptive title
- Steps to reproduce the issue
- Expected and actual behavior
- Screenshots if applicable
- Any relevant logs or error messages
