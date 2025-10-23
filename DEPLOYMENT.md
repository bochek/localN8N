# Deploying to the Cloud with Railway

This guide will walk you through deploying your n8n custom node to the cloud using [Railway](https://railway.app/). Railway is a modern application hosting platform that makes it very easy to get your projects up and running.

## Prerequisites

Before you begin, you will need:

*   A [GitHub](https://github.com/) account.

## Step-by-Step Deployment Guide

### Step 1: Fork this Repository

1.  **Fork the repository:** Click the "Fork" button at the top-right of this page to create your own copy of this project under your GitHub account.

### Step 2: Create a Railway Account

1.  **Sign up for Railway:** Go to [railway.app](https://railway.app/) and click "Login". You can sign up using your GitHub account. This is the easiest way to get started.

### Step 3: Deploy the Project

1.  **Create a new project:** Once you're logged into your Railway dashboard, click the "+ New Project" button.
2.  **Select your repository:** Choose the "Deploy from GitHub repo" option. You'll be asked to authorize Railway to access your GitHub repositories.
3.  **Find your forked repository:** Select the repository you forked in Step 1.
4.  **Let Railway work its magic:** Railway will automatically detect the type of project and start building it. It will use the `start` script we've defined in the `package.json` file.
5.  **Deployment complete:** After a few moments, your project will be deployed! You can see the status of your deployment in the Railway dashboard.

That's it! Your n8n custom node is now deployed to the cloud. You can now use the provided URL from Railway to connect to your custom n8n instance.
