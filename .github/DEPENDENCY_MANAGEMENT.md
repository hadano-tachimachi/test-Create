# Dependency Management Quick Reference

This guide provides quick commands for managing dependencies across different ecosystems.

## Node.js / npm

### Security Audit
```bash
# Run security audit
npm audit

# Fix vulnerabilities automatically
npm audit fix

# Fix only production dependencies
npm audit fix --only=prod

# Show detailed report
npm audit --json
```

### Check for Updates
```bash
# List outdated packages
npm outdated

# Update all packages (respecting semver)
npm update

# Update specific package
npm update package-name

# Check for unused dependencies
npx depcheck
```

### Installation Best Practices
```bash
# Install dependencies (CI/CD)
npm ci

# Install and save to dependencies
npm install package-name

# Install and save to devDependencies
npm install --save-dev package-name
```

## Python / pip

### Security Audit
```bash
# Install audit tools
pip install pip-audit safety

# Run pip-audit
pip-audit

# Run safety check
safety check

# Scan for code security issues
pip install bandit
bandit -r .
```

### Check for Updates
```bash
# List outdated packages
pip list --outdated

# Update specific package
pip install --upgrade package-name

# Update all packages (be careful!)
pip list --outdated --format=json | jq -r '.[] | .name' | xargs pip install -U
```

### Installation Best Practices
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows

# Install from requirements
pip install -r requirements.txt

# Generate requirements file
pip freeze > requirements.txt
```

## Ruby / Bundler

### Security Audit
```bash
# Install bundler-audit
gem install bundler-audit

# Update vulnerability database
bundle audit update

# Run audit
bundle audit check
```

### Check for Updates
```bash
# Check for outdated gems
bundle outdated

# Update all gems
bundle update

# Update specific gem
bundle update gem-name
```

## Go

### Security Audit
```bash
# Install govulncheck
go install golang.org/x/vuln/cmd/govulncheck@latest

# Run vulnerability check
govulncheck ./...
```

### Dependency Management
```bash
# Add dependency
go get package-name

# Remove unused dependencies
go mod tidy

# Update dependencies
go get -u ./...

# Update specific dependency
go get -u package-name
```

## Rust / Cargo

### Security Audit
```bash
# Install cargo-audit
cargo install cargo-audit

# Run audit
cargo audit

# Fix vulnerabilities
cargo audit fix
```

### Check for Updates
```bash
# Install cargo-outdated
cargo install cargo-outdated

# Check for outdated dependencies
cargo outdated

# Update dependencies
cargo update
```

## Docker

### Security Scanning
```bash
# Scan image with Docker Scout
docker scout cves image-name

# Scan with Trivy
docker run aquasec/trivy image image-name

# Scan with Snyk
snyk container test image-name
```

## Universal Tools

### Snyk (Multi-language)
```bash
# Install Snyk
npm install -g snyk

# Authenticate
snyk auth

# Test for vulnerabilities
snyk test

# Monitor project
snyk monitor

# Fix vulnerabilities
snyk fix
```

### OWASP Dependency-Check
```bash
# Download and run
dependency-check --project "Project Name" --scan .
```

## GitHub Actions

All workflow templates are in `.github/workflows/` with `.template` extension.

To activate:
1. Choose the template for your ecosystem
2. Remove the `.template` extension
3. Uncomment the workflow
4. Adjust configuration as needed
5. Commit and push

## Dependabot

Configuration is in `.github/dependabot.yml`.

To activate:
1. Uncomment the section for your ecosystem
2. Update reviewer names
3. Adjust schedule and limits as needed
4. Commit and push

Dependabot will automatically:
- Monitor dependencies
- Create PRs for updates
- Group related updates
- Check for security vulnerabilities

## Emergency Response: Critical Vulnerability

If a critical vulnerability is discovered:

1. **Assess Impact**
   ```bash
   # Check if vulnerable package is used
   npm ls vulnerable-package  # npm
   pip show vulnerable-package  # Python
   ```

2. **Update Immediately**
   ```bash
   # Update the specific package
   npm update vulnerable-package
   pip install --upgrade vulnerable-package
   ```

3. **Test Thoroughly**
   - Run full test suite
   - Manual testing of affected features
   - Check for breaking changes

4. **Deploy ASAP**
   - Follow expedited deployment process
   - Monitor for issues
   - Communicate to stakeholders

## Regular Maintenance Schedule

### Daily (Automated)
- Dependabot checks for updates
- CI/CD runs on PRs

### Weekly (Automated)
- Dependency audit workflows run
- Security scanning

### Monthly (Manual)
- Review Dependabot PRs
- Update development dependencies
- Test major version updates in dev environment
- Review and update this documentation

### Quarterly (Manual)
- Full dependency audit
- Remove unused dependencies
- Evaluate alternatives for problematic dependencies
- Update DEPENDENCY_AUDIT.md

## Best Practices Checklist

- [ ] Use lockfiles and commit them
- [ ] Enable Dependabot or similar automation
- [ ] Set up automated security scanning
- [ ] Review dependencies before adding
- [ ] Test after updating dependencies
- [ ] Keep direct dependencies minimal
- [ ] Document why each dependency is needed
- [ ] Remove unused dependencies regularly
- [ ] Monitor security advisories
- [ ] Have a vulnerability response plan

## Resources

- [npm audit documentation](https://docs.npmjs.com/cli/v10/commands/npm-audit)
- [pip-audit](https://github.com/pypa/pip-audit)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [Snyk](https://snyk.io/)
- [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot)
- [Socket.dev](https://socket.dev/) - Supply chain security
