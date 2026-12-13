# Github-deployment-workflow

## Project Overview

This project demonstrates the fundamentals of Continuous Integration
and Continuous Deployment (CI/CD) using GitHub Actions and GitHub Pages.

The objective is to automate the deployment of a static website whenever
the `index.html` file is modified on the `main` branch.
https://roadmap.sh/projects/github-actions-deployment-workflow
## Technologies Used

- Git and GitHub
- GitHub Actions
- GitHub Pages
- YAML
- HTML
- Linux (Ubuntu Runner)

## Project Structure

```text
Github-deployment-workflow/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── index.html
└── README.md
```

## Workflow Architecture

```mermaid
flowchart TD
    A[Push to main] --> B{index.html modified?}
    B -->|Yes| C[Checkout repository]
    B -->|No| H[No deployment]
    C --> D[Configure GitHub Pages]
    D --> E[Upload Pages artifact]
    E --> F[Deploy to GitHub Pages]
    F --> G[Website published]
```

## Deployment Process

1. A change is pushed to the main branch.
2. GitHub Actions checks whether index.html has been modified.
3. An Ubuntu runner executes the workflow.
4. The repository source code is retrieved.
5. GitHub Pages is configured.
6. The website files are packaged and uploaded as an artifact.
7. The website is automatically deployed to GitHub Pages.

## Trigger Conditions

| Branch | Modified file | Deployment |
|--------|---------------|------------|
| main | index.html | Yes |
| main | README.md | No |
| main | deploy.yml | No |
| dev | index.html | No |
| main | index.html and README.md | Yes |

## Security and Permissions

The workflow follows the principle of least privilege:

- contents: read — Read repository content.
- pages: write — Deploy the website to GitHub Pages.
- id-token: write — Request an OIDC identity token.

## Live Website

[Access the deployed website](https://mtzerarga300.github.io/Github-deployment-workflow/)

## Learning Outcomes

- Understanding CI/CD fundamentals.
- Creating GitHub Actions workflows.
- Configuring event triggers and path filters.
- Working with jobs, runners and steps.
- Managing workflow permissions.
- Creating and uploading deployment artifacts.
- Automating static website deployment.
- Monitoring workflow execution and logs.

## Future Improvements

- Add automated HTML validation.
- Separate build, test and deployment jobs.
- Implement job dependencies.
- Configure deployment concurrency.
- Implement a complete CI/CD pipeline.

## Author

Mohamed Tayeb Zerarga

Engineering Student in Telecommunications — INSA Lyon

Interested in Networking, Cloud Computing and DevOps.
