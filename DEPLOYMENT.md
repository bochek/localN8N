# Deploying to the Cloud with Render

This guide will walk you through deploying your n8n custom node to the cloud using [Render](https://render.com/). Render is a unified cloud to build and run all your apps and websites.

## Prerequisites

Before you begin, you will need:

*   A [GitHub](https://github.com/) account.

## Step-by-Step Deployment Guide

### Step 1: Fork this Repository

1.  **Fork the repository:** Click the "Fork" button at the top-right of this page to create your own copy of this project under your GitHub account.

### Step 2: Create a Render Account

1.  **Sign up for Render:** Go to [render.com](https://render.com/) and click "Get Started". You can sign up using your GitHub account. This is the easiest way to get started.

### Step 3: Deploy the Project

1.  **Create a new Web Service:** Once you're logged into your Render dashboard, click the "New +" button and select "Web Service".
2.  **Select your repository:** Choose "Build and deploy from a Git repository" and connect the repository you forked in Step 1.
3.  **Configure the service:**
    *   **Name:** Give your service a unique name.
    *   **Region:** Choose a region closest to you.
    *   **Branch:** Select the main branch.
    *   **Runtime:** Render will auto-detect `Node`.
    *   **Build Command:** Set this to `pnpm build`.
    *   **Start Command:** Set this to `pnpm start`.
4.  **Launch the service:** Click the "Create Web Service" button.
5.  **Deployment complete:** After a few moments, your project will be deployed! You can see the status of your deployment in the Render dashboard.

That's it! Your n8n custom node is now deployed to the cloud. You can now use the provided URL from Render to connect to your custom n8n instance.
