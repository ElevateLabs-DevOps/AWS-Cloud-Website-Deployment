# Automated Website Deployment on AWS EC2 Using GitHub Actions

## Project Overview

Implemented an automated CI/CD pipeline to deploy a static website on an AWS EC2 instance using GitHub Actions.

The project integrates GitHub with AWS EC2 to automate website deployment. Whenever changes are pushed to the `main` branch, GitHub Actions automatically executes the deployment workflow, establishes an SSH connection to the EC2 instance, and transfers the updated website files to the web server.

## Architecture

 ```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Ubuntu Runner
    |
    | SSH / SCP
    v
AWS EC2 Instance
    |
    v
/var/www/html/
    |
    v
Nginx Web Server
    |
    v
Deployed Website
```

## Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Compute Service | Amazon EC2 |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Remote Access | SSH |
| File Transfer | SCP |
| Web Technologies | HTML, CSS, JavaScript |
| Web Server | Nginx |
| Operating System | Ubuntu Linux |

## Implementation Steps

### 1. Website Development
- Developed a static website using HTML, CSS, and JavaScript.
- Organized the application source code into separate files.

### 2. AWS EC2 Configuration
- Launched an Ubuntu EC2 instance.
- Configured security group rules for required network access.
- Connected to the instance using SSH.
- Installed and configured Nginx to serve the website.
- Prepared the web server directory at `/var/www/html/`.

### 3. GitHub Repository Setup
- Initialized a Git repository in the local project directory.
- Added and committed the website source code.
- Created a GitHub repository and pushed the code to the `main` branch.

### 4. GitHub Actions Configuration
- Created a workflow file at `.github/workflows/deploy.yml`.
- Configured the workflow to trigger automatically on pushes to the `main` branch.
- Added repository secrets for EC2 connection details:
  - `EC2_HOST`
  - `EC2_USERNAME`
  - `EC2_SSH_KEY`

### 5. Automated Deployment
Configured GitHub Actions to perform the following operations:

1. **Checkout:** Retrieves the latest source code from GitHub.
2. **SSH Configuration:** Establishes secure authentication using the stored EC2 private key.
3. **Host Verification:** Adds the EC2 host key to the runner's known hosts.
4. **File Transfer:** Uses SCP to transfer website files to the EC2 instance.
5. **Deployment Verification:** Connects to EC2 and verifies the deployed files.

### 6. Deployment Verification
- Verified the GitHub Actions workflow execution.
- Confirmed that all deployment steps completed successfully.
- Accessed the deployed website through the EC2 public IPv4 address.

## Screenshots

Add screenshots of your actual implementation below.

### AWS EC2 Instance
<img width="1532" height="707" alt="image" src="https://github.com/user-attachments/assets/a7646ea1-7481-43b8-a773-58b61e630c18" />


### GitHub Actions Workflow
<img width="1880" height="857" alt="image" src="https://github.com/user-attachments/assets/bb117893-ecdc-4c8e-a54d-ded3b9517b5c" />


### Deployed Website
<img width="1817" height="962" alt="image" src="https://github.com/user-attachments/assets/bc430bef-f4c4-48d5-bab2-1337d5cfb855" />


## Project Outcome

Successfully implemented an automated website deployment pipeline using GitHub Actions and AWS EC2. Website updates are automatically transferred to the EC2 web server whenever code changes are pushed to the GitHub `main` branch.

## Key Learnings

- Understanding CI/CD pipeline implementation.
- Automating deployments using GitHub Actions.
- Managing AWS EC2 instances and Linux environments.
- Configuring SSH authentication and SCP file transfers.
- Working with Git, GitHub, and YAML workflow configurations.
- Understanding automated application deployment in a cloud environment.

## Future Enhancements

- Integrate automated testing into the workflow.
- Implement Docker-based application deployment.
- Configure deployment notifications.
- Explore monitoring and logging solutions.

 ## Conclusion

This project provided practical experience in implementing a CI/CD pipeline using GitHub Actions and AWS EC2. It demonstrates how source code can be retrieved from GitHub and automatically deployed to a cloud-hosted web server, reducing manual deployment effort.

## Author

Vinay Jonnadula

Aspiring DevOps and Cloud Engineer
