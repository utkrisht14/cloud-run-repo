# Google Cloud Run Setup & Deployment Guide

## 1. Setup GitHub Repository

### Create a New Repository

1. Go to GitHub.
2. Login with your GitHub credentials.
3. Click **+ → New Repository**.
4. Configure the repository:

   * **Repository Name:** `udemy-cloud-monkey-cloud-run-code-repo`
   * **Visibility:** Private
5. Click **Create Repository**.

---

## 2. Generate GitHub Personal Access Token

1. Click on your GitHub profile icon.
2. Go to **Settings**.
3. Navigate to:

   * **Developer Settings**
   * **Personal Access Tokens**
   * **Tokens (Classic)**
4. Click:

   * **Generate New Token**
   * **Generate New Token (Classic)**
5. Configure the token:

   * **Note:** `local-access-token`
   * **Expiration:** No expiration
   * **Scopes:** Select `repo`
6. Click **Generate Token** and securely save the token.

---

## 3. Initialize Local Git Repository

Open Command Prompt or Terminal and navigate to your project root directory.

### Initialize Git

```bash
git init
```

### Configure Git (Only if Git is not already configured)

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config credential.helper store
```

### Commit and Push Initial Code

```bash
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/utkrisht14/cloud-run-repo.git
git push -u origin main
```

---

## 4. Enable Required Google Cloud APIs

Go to:
**Google Cloud Console → APIs & Services → Enable APIs and Services**

Enable the following APIs:

* Artifact Registry API
* Cloud Run API
* Identity and Access Management (IAM) API
* Cloud Build API
* Secret Manager API

---

# Cloud Run Service Deployment using Buildpacks

## 5. Push Application Code to Git Repository

Navigate to your project directory and push the latest code changes.

```bash
git add .
git commit -m "lab-6-build-and-deploy-cloud-run-service-using-buildpacks"
git push
```

---

## 6. Create Cloud Build Trigger

### Navigate to Cloud Build

1. Open **Google Cloud Console**.
2. Go to **Cloud Build → Dashboard**.
3. Click **Setup Build Triggers**.

### Trigger Configuration

| Setting               | Value                                                                               |
| --------------------- |-------------------------------------------------------------------------------------|
| Name                  | `lab-06-get-customers-svc-tr`                                                       |
| Region                | `us-central1`                                                                       |
| Event                 | `Manual Invocation`                                                                 |
| Repository Generation | `2nd gen`                                                                           |
| Repository            | `udemy-cloud-monkey-cloud-run-code-repo`                                            |
| Branch                | `main`                                                                              |
| Configuration         | `Buildpacks`                                                                        |
| Build Directory       | `lab-6-build-and-deploy-cloud-run-service-using-buildpacks/microservices/customers` |
| Image Name            | `europe-west4-docker.pkg.dev/gcp-cicd-demo-496617/cloud-run-repo:latest`            |
| Builder Image         | `gcr.io/buildpacks/builder`                                                         |

---

## 7. Invoke Build Trigger

1. Go to **Cloud Build → Triggers**.
2. Locate the trigger:

   * `lab-06-get-customers-svc-tr`
3. Click **Run**.

This will:

* Build the application using Buildpacks.
* Push the generated container image to Artifact Registry.

---

## 8. Deploy Cloud Run Service

### Create Cloud Run Service

1. Go to **Cloud Run**.
2. Click **Create Service**.

### Service Configuration

| Setting                     | Value                               |
| --------------------------- |-------------------------------------|
| Container Image URL         | Select image from Artifact Registry |
| Service Name                | `lab-06-get-customers-svc`          |
| Region                      | `europe-west4`                      |
| Minimum Number of Instances | `0`                                 |
| Maximum Number of Instances | `1`                                 |
| Authentication              | `Allow unauthenticated invocations` |

### Container Configuration

Expand:
**Container, Networking, Security**

Under the **Container** tab:

| Setting               | Value     |
| --------------------- | --------- |
| Memory                | `256 MiB` |
| CPU                   | `1`       |
| Execution Environment | `Default` |

4. Click **Create**.

---

# Final Outcome

After completing the above steps:

* Source code is stored in GitHub.
* Cloud Build automatically builds container images using Buildpacks.
* Images are stored in Artifact Registry.
* Cloud Run deploys and hosts the containerized application.
* The service becomes accessible through a public HTTPS endpoint.

