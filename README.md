# Product Marketing Automation Workflow

This repository contains an **n8n workflow** that automates the creation of professional product marketing materials (images + videos) from a simple form submission.

---

## 📌 Overview

The workflow streamlines product marketing content generation:

1. **Form Submission** – Collects product photo, title, description, and recipient email.
2. **File Handling** – Uploads and stores the product photo on Google Drive.
3. **Prompt Generation** – Uses an AI agent to craft a hyper-realistic product photography prompt.
4. **Image Generation** – Calls Hugging Face FLUX.1 model to create a studio-quality product image.
5. **File Conversion & Hosting** – Converts the image to a file and uploads it to ImgBB to obtain a public URL.
6. **Video Generation** – Sends the hosted image to RunwayML to generate a 3D rotating product video.
7. **Polling & Retrieval** – Monitors the RunwayML task until the video is complete.
8. **Delivery** – Emails the user with both the hosted image and the generated video link.

---

## 🛠️ Tech Stack

- **n8n** (workflow automation)
- **Google Drive API** – file upload & retrieval
- **Hugging Face Inference API** – product image generation
- **ImgBB API** – image hosting for public sharing
- **RunwayML API** – image-to-video generation
- **Gmail API** – final delivery of marketing assets

---

## 🔑 Requirements

- n8n instance (self-hosted or cloud)
- Google Drive credentials (OAuth2)
- Hugging Face API token
- ImgBB API key
- RunwayML API key
- Gmail credentials

---

## 🚀 Usage

1. Import `Product Videos.json` into your n8n instance.
2. Configure credentials for Google Drive, Hugging Face, ImgBB, RunwayML, and Gmail.
3. Deploy the workflow.
4. Submit the form with product photo, title, description, and your email.
5. Receive polished marketing assets (image + video) directly in your inbox.


