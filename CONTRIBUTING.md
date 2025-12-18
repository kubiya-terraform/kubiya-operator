# Contributing to Kubiya Operator

Thank you for your interest in contributing to the Kubiya Operator Helm chart! This document provides guidelines and instructions for contributing.

## Code of Conduct

This project adheres to the Contributor Covenant [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to support@kubiya.ai.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the issue list as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

- Use a clear and descriptive title
- Describe the exact steps to reproduce the problem
- Provide specific examples to demonstrate the steps
- Describe the behavior you observed after following the steps
- Explain which behavior you expected to see instead and why
- Include Kubernetes and Helm versions
- Include relevant logs and error messages

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

- Use a clear and descriptive title
- Provide a step-by-step description of the suggested enhancement
- Provide specific examples to demonstrate the steps
- Describe the current behavior and explain the behavior you expected to see instead
- Explain why this enhancement would be useful

### Pull Requests

Please follow these steps for sending us your pull requests:

1. Fork the repository
2. Create a new branch from `main` for your changes
3. Make your changes following our coding standards
4. Test your changes thoroughly
5. Update documentation as needed
6. Commit your changes with clear commit messages
7. Push your branch to your fork
8. Submit a pull request

## Helm Chart Development Guidelines

### Chart Structure

- Follow Helm best practices and conventions
- Use semantic versioning for chart versions
- Keep chart dependencies up to date
- Include comprehensive documentation

### Values File

- Provide sensible defaults in `values.yaml`
- Document all configurable parameters
- Use nested values for better organization
- Include comments explaining non-obvious values

### Templates

- Use Helm template functions properly
- Include resource limits and requests
- Use labels and annotations consistently
- Support common Kubernetes features (RBAC, NetworkPolicies, etc.)
- Test templates with different value combinations

### Testing

Before submitting a pull request, please ensure:

1. The chart lints successfully:
   ```bash
   helm lint .
   ```

2. The chart can be installed without errors:
   ```bash
   helm install test-release . --dry-run --debug
   ```

3. Templates render correctly with various value configurations:
   ```bash
   helm template . --values custom-values.yaml
   ```

4. The chart works in a real Kubernetes cluster:
   ```bash
   helm install test-release .
   kubectl get all -l app.kubernetes.io/name=kubiya-operator
   ```

### Documentation

- Update README.md with any new parameters or features
- Add comments to complex template logic
- Update CHANGELOG.md following Keep a Changelog format
- Include examples for common use cases

## Versioning

This project follows [Semantic Versioning](https://semver.org/):

- **MAJOR** version for incompatible API changes
- **MINOR** version for backwards-compatible functionality additions
- **PATCH** version for backwards-compatible bug fixes

When making changes:
- Increment `version` in `Chart.yaml` appropriately
- Update `appVersion` only when the operator application version changes
- Document all changes in CHANGELOG.md

## Commit Message Guidelines

Write clear and meaningful commit messages:

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line

Examples:
```
Add support for custom annotations

- Allow users to specify custom annotations for pods
- Update values.yaml with new parameter
- Add documentation to README.md

Fixes #123
```

## Code Review Process

All submissions require review. We use GitHub pull requests for this purpose:

1. A maintainer will review your pull request
2. Feedback will be provided if changes are needed
3. Once approved, a maintainer will merge your pull request
4. Your contribution will be included in the next release

## Release Process

1. Update version in `Chart.yaml`
2. Update CHANGELOG.md with release notes
3. Create a Git tag for the release
4. Package and publish the Helm chart
5. Update documentation as needed

## Development Environment Setup

### Prerequisites

- Kubernetes cluster (minikube, kind, or cloud provider)
- Helm 3.0+
- kubectl configured to access your cluster

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/kubiyabot/kubiya-operator.git
   cd kubiya-operator
   ```

2. Make your changes to the chart

3. Test locally:
   ```bash
   helm lint .
   helm install test . --dry-run --debug
   ```

4. Deploy to test cluster:
   ```bash
   helm install test .
   ```

5. Verify the deployment:
   ```bash
   kubectl get all
   ```

## Questions?

Don't hesitate to ask questions! You can:

- Open an issue for discussion
- Contact the maintainers at support@kubiya.ai
- Check our documentation at https://docs.kubiya.ai

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0.
