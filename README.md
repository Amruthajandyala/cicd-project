# Automated CI/CD Pipeline for a Flask App

An automated CI/CD pipeline that tests, containerizes, and deploys a Python Flask application to AWS EC2 on every push to GitHub, using GitHub Actions and Docker.

## What It Does

- Every push to the `main` branch triggers the pipeline automatically
- The pipeline tests the app, builds a Docker image, pushes it to Docker Hub, and deploys it live on AWS EC2
- No manual deployment steps are needed after the one-time setup

## Architecture

```text
Developer -> GitHub -> GitHub Actions -> Docker Hub -> AWS EC2 -> Live Flask App
```

## Tools Used

- **Language and framework:** Python, Flask
- **Testing:** pytest
- **Version control:** Git, GitHub
- **CI/CD:** GitHub Actions
- **Containers:** Docker, Docker Hub
- **Cloud:** AWS EC2 (Ubuntu)
- **Web server:** Gunicorn

## Pipeline Stages

1. **Test:** run automated tests with pytest
2. **Build image:** build a Docker image of the Flask app
3. **Push image:** push the image to Docker Hub
4. **Deploy:** connect to the EC2 server over SSH, pull the latest image, and restart the container

## Project Structure

```text
cicd-project/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── images/
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## How to Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Amruthajandyala/cicd-project.git
cd cicd-project
```

### 2. Create and activate a virtual environment (Windows)

```powershell
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the tests

```bash
python -m pytest
```

### 5. Start the app

```bash
python -m flask --app app run
```

Open your browser at http://127.0.0.1:5000

## How to Run with Docker

```bash
docker build -t myapp .
docker run -p 5000:5000 myapp
```

Open your browser at http://127.0.0.1:5000

## Required GitHub Secrets

Add these in **Repo -> Settings -> Secrets and variables -> Actions**:

| Secret | Description |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_TOKEN` | Docker Hub access token (Read & Write) |
| `EC2_HOST` | Public IP of the EC2 server |
| `EC2_SSH_KEY` | Contents of the EC2 `.pem` private key |

## AWS EC2 Setup Summary

- Ubuntu instance (free tier `t2.micro` or `t3.micro`)
- Security group allows port 22 (SSH) and port 80 (HTTP)
- Docker installed, with the `ubuntu` user added to the `docker` group

## Screenshots

### GitHub Actions: successful pipeline run

![Pipeline success]<img width="959" height="507" alt="Screenshot 2026-12-09 214909" src="https://github.com/user-attachments/assets/67427efc-e5d4-458c-8afe-c244f3ac0e11" />



### Flask app: version 1

![App v1]<img width="959" height="503" alt="Screenshot 2026-12-09 215924" src="https://github.com/user-attachments/assets/bc968a16-6f7b-4943-8ec6-dc4bff83486f" />


### Flask app: version 2 (after an automatic deployment)

![App v2]<img width="959" height="507" alt="Screenshot 2026-12-09 214959" src="https://github.com/user-attachments/assets/2d408d5e-1bef-431a-a21b-6ff94209d353" />


### Docker Hub: pushed image

![Docker Hub]<img width="959" height="436" alt="Screenshot 2026-12-09 220130" src="https://github.com/user-attachments/assets/1a1e04b3-b703-4d92-8a42-0f74ec393367" />


### AWS EC2: running instance

![EC2 instance]<img width="956" height="435" alt="Screenshot 2026-12-09 215137" src="https://github.com/user-attachments/assets/24dae8ad-daff-4e8a-ab63-e94a45513dc2" />


## Project Outcome

Built an automated CI/CD pipeline using GitHub Actions, Docker, and AWS EC2 that tests, containerizes, and deploys a Flask application on every commit, reducing deployment to a single `git push`.

## Future Improvements

- Tag Docker images with the build number instead of only `latest`
- Add Trivy for image vulnerability scanning
- Add Slack or email notifications for failed builds
- Provision the EC2 server with Terraform
- Add a rollback step if the health check fails

## Author

**Amrutha Jandyala**
GitHub: https://github.com/Amruthajandyala
