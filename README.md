# Spring Boot GitHub Actions

A curated collection of production-ready GitHub Actions workflows for Spring Boot projects. These workflows cover CI/CD, security scanning, code quality, and Kubernetes deployments.

## Workflows Included

### 🔄 CI Pipeline (`.github/workflows/ci.yml`)
- **Build & Test**: Compiles, runs unit/integration tests with Maven
- **Code Quality**: SpotBugs, PMD, Checkstyle analysis
- **Security Scan**: OWASP Dependency Check + Trivy vulnerability scanning
- Runs on every push and PR to main/develop branches

### ☸️ Deploy to Kubernetes (`.github/workflows/deploy-k8s.yml`)
- Manual deployment with environment selection (staging/production)
- Automatic deployment on GitHub Release
- Uses `kubectl` with OIDC authentication
- Rollout status verification and health checks

### 📦 Dependency Updates (`.github/workflows/dependency-updates.yml`)
- Weekly automated dependency updates (Mondays 6 AM)
- Uses Maven Versions Plugin to detect outdated dependencies
- Creates PR with grouped updates
- Runs on schedule or manual trigger

## Quick Start

1. Copy the `.github` folder to your Spring Boot project
2. Configure the required secrets in your repository settings:
   - `KUBECONFIG` - Base64 encoded kubeconfig for Kubernetes access
   - `REGISTRY` - Your container registry (e.g., ghcr.io, docker.io)
3. Adjust workflow files for your project structure if needed

## Required Secrets

| Secret | Description | Required For |
|--------|-------------|--------------|
| `KUBECONFIG` | Base64 encoded Kubernetes config | Kubernetes deployment |
| `REGISTRY` | Container registry URL | Kubernetes deployment |
| `SONAR_TOKEN` | SonarCloud token (optional) | Code quality |

## Customization

### Java Version
Update the Java version in all workflows:
```yaml
- name: Set up JDK 21
  uses: actions/setup-java@v4
  with:
    java-version: '21'  # Change to your version
    distribution: 'temurin'
```

### Maven Cache
The workflows use Maven cache by default. For Gradle projects, replace:
```yaml
cache: 'maven'  # Change to 'gradle'
```

## Contributing

Feel free to submit PRs with additional workflows or improvements!

## License

MIT License - feel free to use in your projects.