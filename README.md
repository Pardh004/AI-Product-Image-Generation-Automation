# AI Product Image Generation Automation

An end-to-end n8n workflow that accepts product details through a form, uses Google Gemini to create a professional product-photography prompt, generates an image with Cloudflare Workers AI and FLUX.1 Schnell, converts the Base64 response into an image file, and uploads and shares the result through Google Drive.

## Workflow Flow

```text
n8n Form Trigger
        ↓
Upload Product Photo to Google Drive
        ↓
Gemini AI Agent
(Product Photography Prompt Generation)
        ↓
Download Uploaded Product File
        ↓
Cloudflare Workers AI / FLUX.1 Schnell
        ↓
Base64 → Binary Image Conversion
        ↓
Upload Generated Image to Google Drive
        ↓
Share Generated File
        ↓
Form Completion Page
```

## Tech Stack

- n8n
- Google Gemini
- Cloudflare Workers AI
- FLUX.1 Schnell
- Google Drive
- HTTP APIs
- Base64 and binary file handling

## Input

The n8n form collects a product photo, product title, product description, and email address.

## Output

The workflow generates a marketing-oriented product image, converts the AI response into an image file, stores the generated image in Google Drive, enables link sharing, and shows a completion page.

## What I Learned

This project helped me understand AI workflow orchestration, prompt engineering, HTTP API authentication, JSON request handling, Base64 conversion, binary data processing, and Google Drive automation.

## Import and Setup

1. Download `workflow.json`.
2. Import it into n8n.
3. Configure your Google Drive and Google Gemini credentials in n8n.
4. Replace `YOUR_CLOUDFLARE_ACCOUNT_ID` in the Cloudflare HTTP Request URL.
5. Replace `YOUR_CLOUDFLARE_API_TOKEN` with a valid Cloudflare Workers AI token. For a real deployment, store secrets in credentials or environment-backed configuration rather than committing them to Git.
6. Select your Google Drive destination folder.
7. Test the workflow and publish the n8n form.

## Security

No live API keys are included in this repository. Never commit Cloudflare, Gemini, Google, or other API secrets to a public repository.


## Workflow Architecture

The complete n8n workflow connects form input, AI-powered prompt generation, image generation, file conversion, and Google Drive automation into a single end-to-end pipeline.

![AI Image Generation N8N Workflow](AI%20Image%20Generation%20N8N%20Workflow.jpeg)


## Generated Output

Below is a sample product image generated through the automated workflow using the AI-enhanced product photography prompt and FLUX.1 Schnell.

![Generated Product Image](generated-product-image.jpeg.jpg)
