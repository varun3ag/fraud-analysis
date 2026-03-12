# Contributing to Fraud Detection & Analysis Project

Thank you for your interest in contributing! Here are guidelines to help you get started.

## 🚀 Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/fraud-analysis.git
   cd fraud-analysis
   ```
3. **Create a branch** for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 📝 Contribution Types

### Bug Reports
- Use GitHub Issues to report bugs
- Include steps to reproduce
- Include Python version and environment details
- Attach screenshots if applicable

### Feature Requests
- Open a GitHub Issue with the label "enhancement"
- Describe the feature and why it would be useful
- Include code examples if possible

### Code Contributions
- Follow PEP 8 style guidelines
- Add docstrings to functions
- Include comments for complex logic
- Write clean, readable code

### Documentation
- Improve README.md
- Add docstrings to code
- Create tutorials or examples
- Fix typos and clarify explanations

## 💻 Development Workflow

### 1. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Make your changes
- Edit files as needed
- Test your changes locally
- Run notebooks to verify functionality

### 4. Commit your changes
```bash
git add .
git commit -m "Add feature: description of change"
```

Use clear, descriptive commit messages:
- ✅ "Add feature: implement cross-validation"
- ❌ "Fix stuff"

### 5. Push to your fork
```bash
git push origin feature/your-feature-name
```

### 6. Create a Pull Request
- Go to GitHub and create a PR
- Describe what you changed and why
- Reference any related issues (#123)
- Wait for review and feedback

## ✅ Code Standards

### Style
- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- Use meaningful variable names
- Keep functions focused and small
- Add type hints where possible

### Documentation
```python
def calculate_accuracy(y_true, y_pred):
    """
    Calculate accuracy score of predictions.
    
    Parameters:
    -----------
    y_true : array-like
        Ground truth labels
    y_pred : array-like
        Predicted labels
    
    Returns:
    --------
    float
        Accuracy score between 0 and 1
    """
    pass
```

### Testing
- Test your code locally before pushing
- Run notebooks start to finish
- Verify models train without errors
- Check for any warnings or deprecations

## 📋 Before Submitting a PR

- [ ] Code follows PEP 8 guidelines
- [ ] All functions have docstrings
- [ ] Code is tested and works locally
- [ ] Notebooks run without errors
- [ ] No hardcoded paths or credentials
- [ ] Commit messages are clear
- [ ] PR description is detailed

## 🎯 PR Review Process

1. We'll review your PR within a few days
2. May request changes or improvements
3. Once approved, we'll merge it
4. You'll be added as a contributor!

## 📚 Resources

- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/)
- [Git Documentation](https://git-scm.com/doc)
- [Jupyter Best Practices](https://nbclean.readthedocs.io/)

## ❓ Questions?

- Check existing issues and discussions
- Ask in issue comments
- Open a new discussion thread
- Email: [your.email@example.com]

## 🙌 Thank You!

Your contributions help make this project better. We appreciate your time and effort!

---

**Happy contributing!** 🚀
