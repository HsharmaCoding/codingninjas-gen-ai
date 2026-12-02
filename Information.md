# Automating Deployment with CI/CD

This guide explains how to configure GitHub Actions to build a Docker
image and automatically deploy the application to Google Cloud Run
whenever changes are committed to the GitHub repository.

## 1. GitHub Setup

### 1.1 Create the repository

Create the GitHub repository:

<https://github.com/HsharmaCoding/codingninjas-gen-ai>

### 1.2 Add the deployment files

Create the following files in the repository:

-   `Dockerfile` --- contains the instructions to build the
    application's Docker image.
-   `.dockerignore` --- lists files and folders that should be excluded
    from the Docker build context. Make sure the `.env` file is excluded
    so environment secrets are not copied into the image.
-   `.github/workflows/deploy.yaml` --- contains the GitHub Actions
    workflow for building and deploying the application.

### 1.3 Configure GitHub Actions secrets

In the GitHub repository, go to **Settings → Secrets and variables →
Actions** and add these repository secrets:

  -----------------------------------------------------------------------
  Secret name                         Value
  ----------------------------------- -----------------------------------
  `GCP_PROJECT`                       The Google Cloud project ID.

  `GCP_SA_KEY`                        The JSON key generated for the
                                      Google Cloud service account. Copy
                                      the complete JSON key contents into
                                      this secret.

  `GEMINI_API_KEY`                    The Gemini API key used to access
                                      the AI model.
  -----------------------------------------------------------------------

Keep these values in GitHub Actions secrets. Do not commit API keys,
service-account keys, or the `.env` file to the repository.

### 1.4 Automatic deployment

After the workflow is configured, committing and pushing changes to the
branch monitored by `deploy.yaml` will trigger GitHub Actions.

The workflow will build the Docker image, publish it to Google Artifact
Registry, and deploy the updated image to Google Cloud Run, according to
the steps configured in the workflow.

## 2. Google Cloud Setup

### 2.1 Enable the required APIs

1.  Open the [Google Cloud Console](https://console.cloud.google.com/).
2.  Select the Google Cloud project that will host the application.
3.  Go to **APIs & Services → Library**.
4.  Search for and enable these APIs:
    -   **Artifact Registry API**
    -   **Cloud Run Admin API**

### 2.2 Create an Artifact Registry repository

1.  In Google Cloud Console, open **Artifact Registry**.
2.  Select **Create repository**.
3.  Enter the repository name: `genai-app`.
4.  Complete the repository creation.

### 2.3 Create a service account

1.  Open **IAM & Admin → Service Accounts**.

2.  Select **Create service account**.

3.  Enter a service account name and service account ID.

4.  Continue to the permissions step.

5.  Assign the following roles to the service account:

    -   **Artifact Registry Administrator**
    -   **Artifact Registry Writer**
    -   **Cloud Run Admin**
    -   **Service Account User**

6.  Complete the service-account creation.

> Grant only the permissions required by your deployment. The roles
> above are the roles specified in these setup notes; review whether all
> are needed for your workflow and deployment configuration.

### 2.4 Generate a service-account JSON key

1.  Open the newly created service account.
2.  Go to its **Keys** section.
3.  Select **Add key → Create new key**.
4.  Choose **JSON** and create the key.
5.  Google Cloud will download the JSON key file.

Treat the downloaded key as a password. Do not commit it to GitHub or
share it publicly.

### 2.5 Add the service-account key to GitHub

1.  Open the GitHub repository.
2.  Go to **Settings → Secrets and variables → Actions**.
3.  Create a repository secret named `GCP_SA_KEY`.
4.  Open the downloaded JSON key file in a text editor.
5.  Copy the complete JSON contents and paste them as the value of the
    `GCP_SA_KEY` secret.
6.  Save the secret.

Also make sure the `GCP_PROJECT` and `GEMINI_API_KEY` secrets have been
added as described in Section 1.3.

## 3. Deployment Flow

The intended deployment flow is:

1.  A developer commits and pushes code to the configured GitHub branch.
2.  GitHub Actions starts the workflow defined in
    `.github/workflows/deploy.yaml`.
3.  The workflow authenticates to Google Cloud using the configured
    service-account credentials.
4.  The workflow builds the Docker image.
5.  The image is pushed to the `genai-app` Artifact Registry repository.
6.  The workflow deploys the image to Google Cloud Run.
7.  The updated application is available through the Cloud Run service
    URL.

## 4. Important Notes

-   The workflow must be configured with the correct GitHub branch
    trigger.
-   The Docker image name, Artifact Registry location, Google Cloud
    project ID, and Cloud Run service name must match the actual Google
    Cloud resources.
-   The GitHub Actions workflow must pass `GEMINI_API_KEY` to the
    deployed application securely, for example through the deployment
    environment configuration. Adding it as a GitHub secret alone does
    not automatically make it available inside the running container.
-   Exclude `.env` from the Docker build context using `.dockerignore`.
-   Do not add the downloaded service-account JSON file to the
    repository.
-   The exact build, authentication, push, and deployment commands are
    defined by the contents of `deploy.yaml`; this guide describes the
    setup and intended flow.
