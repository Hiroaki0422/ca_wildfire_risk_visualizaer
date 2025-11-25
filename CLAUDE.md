# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working on the California Wildfire Risk Visualizer project.

## Project Overview

**Project Name:** California Wildfire Risk Visualizer
**Repository:** ca_wildfire_risk_visualizaer (note: typo in repo name)
**Purpose:** A Python-based application for visualizing wildfire risk data in California
**Stage:** Initial development (new project)

### Project Goals
- Visualize wildfire risk data across California regions
- Provide data-driven insights for wildfire prevention and response
- Create interactive visualizations for stakeholders
- Support data analysis and reporting capabilities

## Technology Stack

### Primary Language
- **Python 3.x** - Main development language

### Expected Dependencies (to be added as needed)
- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, plotly, folium (for maps)
- **Web Framework:** Flask/Django or Streamlit (TBD based on requirements)
- **GIS/Mapping:** geopandas, shapely
- **Data Sources:** APIs for weather, fire data, geographical data

### Package Management
The project supports multiple Python package managers (choose based on team preference):
- pip (requirements.txt)
- poetry (poetry.lock)
- pipenv (Pipfile)
- pdm (pdm.lock)
- uv (uv.lock)

**Recommendation:** Use the package manager that first gets established in the project.

## Repository Structure

### Current State
```
.
├── .git/
├── .gitignore
└── CLAUDE.md (this file)
```

### Recommended Structure (to be created as needed)
```
ca_wildfire_risk_visualizaer/
├── src/                    # Source code
│   ├── data/              # Data processing modules
│   ├── visualization/     # Visualization components
│   ├── utils/             # Utility functions
│   └── main.py           # Entry point
├── tests/                 # Test files
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── data/                  # Data files (gitignored)
│   ├── raw/              # Raw data files
│   ├── processed/        # Processed data
│   └── external/         # External datasets
├── notebooks/             # Jupyter notebooks for analysis
├── docs/                  # Documentation
├── scripts/              # Utility scripts
├── .env.example          # Example environment variables
├── requirements.txt      # or pyproject.toml
├── README.md             # Project documentation
├── CLAUDE.md             # This file
└── .gitignore
```

## Development Workflows

### Setting Up Development Environment

1. **Clone Repository**
   ```bash
   git clone <repo-url>
   cd ca_wildfire_risk_visualizaer
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   # or poetry install, pipenv install, etc.
   ```

4. **Set Up Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env with necessary API keys and configurations
   ```

### Git Workflow

**Current Branch:** `claude/claude-md-mif0qbzx9s3x6acu-01VX9ynax96LfcYaxbmEejQ7`
**Main Branch:** (to be determined - likely `main` or `master`)

#### Branch Naming Conventions
- Feature branches: `feature/description`
- Bug fixes: `fix/description`
- Documentation: `docs/description`
- AI assistant branches: `claude/session-id`

#### Commit Message Guidelines
- Use clear, descriptive commit messages
- Format: `type: description`
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- Example: `feat: add wildfire risk heatmap visualization`

#### Git Push/Pull Best Practices
- Always push to designated branches
- Use `git push -u origin <branch-name>` for first push
- For network failures, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Fetch specific branches: `git fetch origin <branch-name>`

### Code Quality Standards

#### Python Style Guide
- Follow PEP 8 conventions
- Use type hints where appropriate
- Maximum line length: 88 characters (Black formatter default)
- Use meaningful variable and function names

#### Code Organization
- Keep functions focused and single-purpose
- Maximum function length: ~50 lines (guideline, not hard rule)
- Use classes for related functionality
- Separate concerns (data processing, visualization, business logic)

#### Documentation
- Add docstrings to all functions, classes, and modules
- Use Google-style or NumPy-style docstrings
- Document complex algorithms and data transformations
- Keep inline comments for non-obvious code only

### Testing Standards

#### Test Framework
- Use `pytest` for testing
- Test files should match pattern: `test_*.py` or `*_test.py`
- Place tests in `tests/` directory mirroring source structure

#### Test Coverage
- Aim for >80% code coverage
- Prioritize testing:
  - Data processing functions
  - API integrations
  - Critical visualization logic
  - Edge cases and error handling

#### Running Tests
```bash
pytest                          # Run all tests
pytest tests/unit/             # Run unit tests only
pytest --cov=src               # Run with coverage report
pytest -v                      # Verbose output
```

### Code Review Checklist

Before committing code, ensure:
- [ ] Code follows PEP 8 style guidelines
- [ ] All functions have docstrings
- [ ] Type hints are used where appropriate
- [ ] Tests are written and passing
- [ ] No sensitive data or API keys in code
- [ ] Dependencies are properly documented
- [ ] Error handling is implemented
- [ ] Code is DRY (Don't Repeat Yourself)

## Key Conventions

### File Naming
- Use lowercase with underscores: `wildfire_data_processor.py`
- Be descriptive but concise
- Avoid abbreviations unless widely understood

### Import Organization
Follow this order (with blank lines between groups):
1. Standard library imports
2. Third-party imports
3. Local application imports

```python
import os
from datetime import datetime

import pandas as pd
import numpy as np

from src.utils import data_loader
from src.visualization import map_generator
```

### Environment Variables
- Store sensitive data (API keys, credentials) in `.env`
- Never commit `.env` to version control
- Provide `.env.example` with placeholder values
- Use `python-dotenv` to load environment variables

### Data Handling
- Keep raw data separate from processed data
- Document data sources and transformations
- Use version control for data processing scripts, not data files
- Consider data validation and cleaning steps
- Handle missing data appropriately

### Error Handling
- Use specific exception types
- Provide meaningful error messages
- Log errors appropriately
- Fail gracefully with user-friendly messages

```python
try:
    data = load_wildfire_data(source)
except FileNotFoundError:
    logger.error(f"Data file not found: {source}")
    raise
except pd.errors.ParserError as e:
    logger.error(f"Failed to parse data: {e}")
    return None
```

## Data Sources and APIs

### Expected Data Sources
- CAL FIRE (California Department of Forestry and Fire Protection)
- NOAA (National Oceanic and Atmospheric Administration)
- NASA FIRMS (Fire Information for Resource Management System)
- US Forest Service
- Weather APIs (OpenWeather, Weather.gov)

### API Integration Guidelines
- Use environment variables for API keys
- Implement rate limiting and retries
- Cache API responses when appropriate
- Document API endpoints and response formats
- Handle API errors gracefully

## Security Considerations

### What NOT to Commit
- API keys and credentials (use `.env`)
- Personal data or PII
- Large data files (use `.gitignore`)
- Database credentials
- Secret tokens

### Data Privacy
- Ensure compliance with data usage policies
- Anonymize personal data if present
- Document data retention policies
- Follow best practices for data handling

## Performance Guidelines

### Data Processing
- Use vectorized operations with pandas/numpy
- Avoid loops when possible
- Profile code to identify bottlenecks
- Consider chunking for large datasets
- Use appropriate data types to minimize memory

### Visualization
- Optimize rendering for large datasets
- Consider data aggregation for performance
- Use appropriate visualization libraries
- Implement caching for expensive operations

## AI Assistant-Specific Guidelines

### When Creating New Features
1. **Read existing code first** - Always check for existing implementations
2. **Follow established patterns** - Maintain consistency with existing code
3. **Ask clarifying questions** - When requirements are ambiguous
4. **Update documentation** - Keep CLAUDE.md and other docs current
5. **Write tests** - Include tests with new functionality

### When Fixing Bugs
1. **Reproduce the issue** - Understand the problem fully
2. **Write a failing test** - Capture the bug
3. **Implement minimal fix** - Don't over-engineer
4. **Verify the fix** - Ensure test passes
5. **Check for similar issues** - Look for related bugs

### Code Modification Best Practices
- Prefer editing existing files over creating new ones
- Don't add features beyond what's requested
- Avoid premature optimization
- Don't refactor unrelated code
- Keep changes focused and minimal
- Avoid backwards-compatibility hacks for unused code

### Security Awareness
- Never introduce SQL injection vulnerabilities
- Avoid XSS vulnerabilities in web interfaces
- Validate and sanitize user inputs
- Don't trust external data sources
- Follow OWASP Top 10 guidelines

### Communication Style
- Be concise and clear
- Use technical accuracy over validation
- Provide specific file references: `file_path:line_number`
- Focus on facts and problem-solving
- Admit uncertainty when applicable

## Common Tasks

### Adding a New Data Source
1. Create module in `src/data/`
2. Implement data fetching and processing
3. Add configuration to `.env.example`
4. Write tests in `tests/unit/data/`
5. Document in `docs/data_sources.md`
6. Update dependencies

### Creating a New Visualization
1. Create module in `src/visualization/`
2. Implement visualization function/class
3. Add example usage in `notebooks/`
4. Write tests if applicable
5. Document parameters and usage
6. Consider performance for large datasets

### Running the Application
(To be defined based on chosen framework)
```bash
# Example for Streamlit
streamlit run src/main.py

# Example for Flask
python src/main.py
```

## Useful Commands

### Development
```bash
# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run linter
ruff check .

# Format code
black .

# Type checking
mypy src/
```

### Testing
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/unit/test_data_processor.py
```

### Git
```bash
# Create and switch to new branch
git checkout -b feature/new-feature

# Stage and commit
git add .
git commit -m "feat: add new feature"

# Push to remote
git push -u origin feature/new-feature
```

## Project Roadmap

### Phase 1: Foundation (Current)
- [ ] Set up project structure
- [ ] Define data sources
- [ ] Establish development environment
- [ ] Create basic data processing pipeline

### Phase 2: Core Functionality
- [ ] Implement data fetching and processing
- [ ] Create basic visualizations
- [ ] Build interactive map interface
- [ ] Add data filtering and analysis

### Phase 3: Enhancement
- [ ] Add real-time data updates
- [ ] Implement advanced analytics
- [ ] Create user dashboard
- [ ] Add export capabilities

### Phase 4: Deployment
- [ ] Set up CI/CD pipeline
- [ ] Deploy to production
- [ ] Monitor and optimize
- [ ] User documentation

## Resources

### Documentation
- Python: https://docs.python.org/3/
- pandas: https://pandas.pydata.org/docs/
- pytest: https://docs.pytest.org/

### California Wildfire Data
- CAL FIRE: https://www.fire.ca.gov/
- NOAA: https://www.noaa.gov/
- NASA FIRMS: https://firms.modaps.eosdis.nasa.gov/

### Geographic Data
- California Open Data: https://data.ca.gov/
- US Census Bureau: https://www.census.gov/geographies.html

## Troubleshooting

### Common Issues

**Import errors**
- Ensure virtual environment is activated
- Verify all dependencies are installed
- Check Python version compatibility

**Data loading failures**
- Verify data file paths
- Check file permissions
- Ensure data format is correct
- Validate API credentials

**Visualization not rendering**
- Check data format and types
- Verify library versions
- Review error messages carefully
- Check for missing dependencies

## Contributing

### For AI Assistants
1. Always read this CLAUDE.md before starting work
2. Follow all conventions and guidelines
3. Update this document if you discover new patterns
4. Ask for clarification when uncertain
5. Keep changes focused and documented

### For Human Developers
1. Review AI-generated code carefully
2. Provide clear, specific requirements
3. Update CLAUDE.md with new conventions
4. Maintain code quality standards
5. Document architectural decisions

## Version History

- **v1.0** (2025-11-25): Initial CLAUDE.md creation
  - Project structure guidelines
  - Development workflows
  - Key conventions and best practices
  - Security and performance guidelines

---

**Last Updated:** 2025-11-25
**Maintained By:** Project Team and AI Assistants
**Questions?** Review this document first, then consult with project maintainers.
