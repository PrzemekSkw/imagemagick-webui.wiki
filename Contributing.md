<html><head></head><body><h1>Contributing</h1>
<p>How to contribute to ImageMagick WebGUI.</p>
<hr>
<h2>Welcome!</h2>
<p>Thank you for considering contributing to ImageMagick WebGUI! Every contribution helps make this project better.</p>
<hr>
<h2>Ways to Contribute</h2>

Type | Description
-- | --
🐛 Bug Reports | Found a bug? Open an issue
✨ Feature Requests | Have an idea? Suggest it
📖 Documentation | Improve docs and wiki
💻 Code | Fix bugs or add features
🧪 Testing | Test and report issues
🌍 Translations | Help translate the UI


<p>Examples:</p>
<ul>
<li><code>feature/dark-mode-toggle</code></li>
<li><code>fix/upload-timeout</code></li>
<li><code>docs/api-examples</code></li>
</ul>
<h3>Commit Messages</h3>
<p>Follow <a href="https://www.conventionalcommits.org/">Conventional Commits</a>:</p>
<pre><code>type(scope): description

[optional body]

[optional footer]
</code></pre>
<p><strong>Types:</strong></p>
<ul>
<li><code>feat</code>: New feature</li>
<li><code>fix</code>: Bug fix</li>
<li><code>docs</code>: Documentation</li>
<li><code>style</code>: Formatting (no code change)</li>
<li><code>refactor</code>: Code restructuring</li>
<li><code>test</code>: Adding tests</li>
<li><code>chore</code>: Maintenance</li>
</ul>
<p><strong>Examples:</strong></p>
<pre><code>feat(editor): add brightness slider
fix(upload): handle large files correctly
docs(wiki): add API examples
refactor(api): simplify auth middleware
</code></pre>
<h3>Code Style</h3>
<p><strong>Python (Backend):</strong></p>
<ul>
<li>Follow PEP 8</li>
<li>Use type hints</li>
<li>Max line length: 100 characters</li>
<li>Use Black formatter</li>
</ul>
<pre><code class="language-bash"># Format code
black app/

# Check style
flake8 app/
</code></pre>
<p><strong>TypeScript (Frontend):</strong></p>
<ul>
<li>Use ESLint + Prettier</li>
<li>Prefer functional components</li>
<li>Use TypeScript strictly</li>
</ul>
<pre><code class="language-bash"># Format code
npm run format

# Check style
npm run lint
</code></pre>
<hr>
<h2>Pull Request Process</h2>
<h3>1. Update Your Branch</h3>
<pre><code class="language-bash">git fetch origin
git rebase origin/main
</code></pre>
<h3>2. Run Tests</h3>
<pre><code class="language-bash"># Backend
cd backend
pytest

# Frontend
cd frontend
npm test
</code></pre>
<h3>3. Push Changes</h3>
<pre><code class="language-bash">git push origin feature/your-feature-name
</code></pre>
<h3>4. Open Pull Request</h3>
<ol>
<li>Go to GitHub</li>
<li>Click "New Pull Request"</li>
<li>Select your branch</li>
<li>Fill in the template:</li>
</ol>
<pre><code class="language-markdown">## Description
Brief description of changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation
- [ ] Refactoring

## Testing
How did you test this?

## Screenshots (if applicable)
Add screenshots for UI changes.

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] No new warnings
</code></pre>
<h3>5. Code Review</h3>
<ul>
<li>Maintainers will review your PR</li>
<li>Address any feedback</li>
<li>Once approved, it will be merged</li>
</ul>
<hr>
<h2>Issue Guidelines</h2>
<h3>Bug Reports</h3>
<p>Include:</p>
<ol>
<li><strong>Description</strong> - What happened?</li>
<li><strong>Expected</strong> - What should happen?</li>
<li><strong>Steps to reproduce</strong> - How to trigger the bug?</li>
<li><strong>Environment</strong> - OS, browser, Docker version</li>
<li><strong>Screenshots/Logs</strong> - Visual evidence</li>
</ol>
<p><strong>Template:</strong></p>
<pre><code class="language-markdown">**Bug Description**
A clear description of the bug.

**To Reproduce**
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior**
What should happen instead.

**Screenshots**
If applicable.

**Environment**
- OS: Ubuntu 22.04
- Browser: Chrome 120
- Docker: 24.0.7
</code></pre>
<h3>Feature Requests</h3>
<p>Include:</p>
<ol>
<li><strong>Problem</strong> - What problem does this solve?</li>
<li><strong>Solution</strong> - How should it work?</li>
<li><strong>Alternatives</strong> - Other solutions considered?</li>
<li><strong>Context</strong> - Why is this important?</li>
</ol>
<hr>
<h2>Project Structure</h2>
<pre><code>imagemagick-webui/
├── backend/
│   ├── app/
│   │   ├── api/          # API endpoints
│   │   ├── core/         # Config, security
│   │   ├── models/       # Database models
│   │   ├── services/     # Business logic
│   │   └── workers/      # Background tasks
│   └── tests/            # Backend tests
├── frontend/
│   ├── app/              # Next.js pages
│   ├── components/       # React components
│   └── lib/              # Utilities
├── docs/
│   └── wiki/             # Documentation
└── docker-compose.yml
</code></pre>
<hr>
<h2>Adding New Features</h2>
<h3>Backend Feature</h3>
<ol>
<li>Create API endpoint in <code>backend/app/api/</code></li>
<li>Add service logic in <code>backend/app/services/</code></li>
<li>Add tests in <code>backend/tests/</code></li>
<li>Update API docs</li>
</ol>
<h3>Frontend Feature</h3>
<ol>
<li>Create component in <code>frontend/components/</code></li>
<li>Add to page in <code>frontend/app/</code></li>
<li>Update store if needed</li>
<li>Add tests</li>
</ol>
<h3>New ImageMagick Operation</h3>
<ol>
<li>Add to whitelist in <code>backend/app/services/imagemagick.py</code></li>
<li>Create UI controls in frontend</li>
<li>Add to documentation</li>
<li>Test thoroughly</li>
</ol>
<hr>
<h2>Testing</h2>
<h3>Backend Tests</h3>
<pre><code class="language-bash">cd backend

# Run all tests
pytest

# Run specific test
pytest tests/test_images.py

# With coverage
pytest --cov=app
</code></pre>
<h3>Frontend Tests</h3>
<pre><code class="language-bash">cd frontend

# Run tests
npm test

# Watch mode
npm test -- --watch
</code></pre>
<hr>
<h2>Documentation</h2>
<h3>Wiki Pages</h3>
<ol>
<li>Create <code>.md</code> file in <code>docs/wiki/</code></li>
<li>Use proper Markdown formatting</li>
<li>Add internal links: <code>[[Page Name]]</code></li>
<li>Include examples and screenshots</li>
</ol>
<h3>Code Comments</h3>
<ul>
<li>Document complex logic</li>
<li>Add docstrings to functions</li>
<li>Keep comments up to date</li>
</ul>
<hr>
<h2>Community</h2>
<h3>Communication</h3>
<ul>
<li><strong>Issues</strong> - Bug reports and features</li>
<li><strong>Discussions</strong> - Questions and ideas</li>
<li><strong>Pull Requests</strong> - Code contributions</li>
</ul>
<h3>Code of Conduct</h3>
<ul>
<li>Be respectful and inclusive</li>
<li>Welcome newcomers</li>
<li>Provide constructive feedback</li>
<li>Focus on the project goals</li>
</ul>
<hr>
<h2>Recognition</h2>
<p>Contributors are recognized in:</p>
<ul>
<li>README.md contributors section</li>
<li>Release notes</li>
<li>GitHub contributors page</li>
</ul>
<hr>
<h2>Questions?</h2>
<ul>
<li>Open a Discussion on GitHub</li>
<li>Check existing issues first</li>
<li>Read the documentation</li>
</ul>
<hr>
<h2>Thank You! 🙏</h2>
<p>Every contribution, no matter how small, is valued. Thank you for helping improve ImageMagick WebGUI!</p>
<hr>
<h2>Next Steps</h2>
<ul>
<li>[[Architecture]] - Understand the codebase</li>
<li>[[Testing]] - Learn testing practices</li>
<li>[[Deployment]] - Deploy your changes</li>
</ul></body></html># Contributing

How to contribute to ImageMagick WebGUI.

---

## Welcome!

Thank you for considering contributing to ImageMagick WebGUI! Every contribution helps make this project better.

---

## Ways to Contribute

| Type | Description |
|------|-------------|
| 🐛 **Bug Reports** | Found a bug? Open an issue |
| ✨ **Feature Requests** | Have an idea? Suggest it |
| 📖 **Documentation** | Improve docs and wiki |
| 💻 **Code** | Fix bugs or add features |
| 🧪 **Testing** | Test and report issues |
| 🌍 **Translations** | Help translate the UI |

---

## Getting Started

### 1. Fork the Repository

Click "Fork" on GitHub to create your own copy.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR-USERNAME/imagemagick-webui.git
cd imagemagick-webui
```

### 3. Set Up Development Environment

```bash
# Start with Docker
docker compose up --build

# Or manually:

# Backend
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

### 4. Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

---

## Development Workflow

### Branch Naming

| Prefix | Use For |
|--------|---------|
| `feature/` | New features |
| `fix/` | Bug fixes |
| `docs/` | Documentation |
| `refactor/` | Code refactoring |
| `test/` | Adding tests |

Examples:
- `feature/dark-mode-toggle`
- `fix/upload-timeout`
- `docs/api-examples`

### Commit Messages

Follow [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/):

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting (no code change)
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

**Examples:**
```
feat(editor): add brightness slider
fix(upload): handle large files correctly
docs(wiki): add API examples
refactor(api): simplify auth middleware
```

### Code Style

**Python (Backend):**
- Follow PEP 8
- Use type hints
- Max line length: 100 characters
- Use Black formatter

```bash
# Format code
black app/

# Check style
flake8 app/
```

**TypeScript (Frontend):**
- Use ESLint + Prettier
- Prefer functional components
- Use TypeScript strictly

```bash
# Format code
npm run format

# Check style
npm run lint
```

---

## Pull Request Process

### 1. Update Your Branch

```bash
git fetch origin
git rebase origin/main
```

### 2. Run Tests

```bash
# Backend
cd backend
pytest

# Frontend
cd frontend
npm test
```

### 3. Push Changes

```bash
git push origin feature/your-feature-name
```

### 4. Open Pull Request

1. Go to GitHub
2. Click "New Pull Request"
3. Select your branch
4. Fill in the template:

```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation
- [ ] Refactoring

## Testing
How did you test this?

## Screenshots (if applicable)
Add screenshots for UI changes.

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] No new warnings
```

### 5. Code Review

- Maintainers will review your PR
- Address any feedback
- Once approved, it will be merged

---

## Issue Guidelines

### Bug Reports

Include:
1. **Description** - What happened?
2. **Expected** - What should happen?
3. **Steps to reproduce** - How to trigger the bug?
4. **Environment** - OS, browser, Docker version
5. **Screenshots/Logs** - Visual evidence

**Template:**
```markdown
**Bug Description**
A clear description of the bug.

**To Reproduce**
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior**
What should happen instead.

**Screenshots**
If applicable.

**Environment**
- OS: Ubuntu 22.04
- Browser: Chrome 120
- Docker: 24.0.7
```

### Feature Requests

Include:
1. **Problem** - What problem does this solve?
2. **Solution** - How should it work?
3. **Alternatives** - Other solutions considered?
4. **Context** - Why is this important?

---

## Project Structure

```
imagemagick-webui/
├── backend/
│   ├── app/
│   │   ├── api/          # API endpoints
│   │   ├── core/         # Config, security
│   │   ├── models/       # Database models
│   │   ├── services/     # Business logic
│   │   └── workers/      # Background tasks
│   └── tests/            # Backend tests
├── frontend/
│   ├── app/              # Next.js pages
│   ├── components/       # React components
│   └── lib/              # Utilities
├── docs/
│   └── wiki/             # Documentation
└── docker-compose.yml
```

---

## Adding New Features

### Backend Feature

1. Create API endpoint in `backend/app/api/`
2. Add service logic in `backend/app/services/`
3. Add tests in `backend/tests/`
4. Update API docs

### Frontend Feature

1. Create component in `frontend/components/`
2. Add to page in `frontend/app/`
3. Update store if needed
4. Add tests

### New ImageMagick Operation

1. Add to whitelist in `backend/app/services/imagemagick.py`
2. Create UI controls in frontend
3. Add to documentation
4. Test thoroughly

---

## Testing

### Backend Tests

```bash
cd backend

# Run all tests
pytest

# Run specific test
pytest tests/test_images.py

# With coverage
pytest --cov=app
```

### Frontend Tests

```bash
cd frontend

# Run tests
npm test

# Watch mode
npm test -- --watch
```

---

## Documentation

### Wiki Pages

1. Create `.md` file in `docs/wiki/`
2. Use proper Markdown formatting
3. Add internal links: `[[Page Name]]`
4. Include examples and screenshots

### Code Comments

- Document complex logic
- Add docstrings to functions
- Keep comments up to date

---

## Community

### Communication

- **Issues** - Bug reports and features
- **Discussions** - Questions and ideas
- **Pull Requests** - Code contributions

### Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Provide constructive feedback
- Focus on the project goals

---

## Recognition

Contributors are recognized in:
- README.md contributors section
- Release notes
- GitHub contributors page

---

## Questions?

- Open a Discussion on GitHub
- Check existing issues first
- Read the documentation

---

## Thank You! 🙏

Every contribution, no matter how small, is valued. Thank you for helping improve ImageMagick WebGUI!

---

## Next Steps

- [[Architecture]] - Understand the codebase
- [[Testing]] - Learn testing practices
- [[Deployment]] - Deploy your changes