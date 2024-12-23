# Tutorials

## How to Get a Gemini API Key

This tutorial will guide you through the steps to obtain a Gemini API key for accessing the Google Generative AI services.

---

### Step 1: Log in to Google Cloud Console

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Sign in using your Google account.

---

### Step 2: Create or Select a Project

1. In the Cloud Console, navigate to the **Project Selector** at the top of the page. This should be next to the Google Cloud logo at the left.
2. **Create a new project.**

---


### Step 3: Generate API Key

1. Go to the [Google AI Studio API Key](https://aistudio.google.com/apikey) page
2. Click "Create API key"
3. Choose the project you just created
4. Click "Create API key in existing project"
5. Wait for it to generate, then click "Copy"


### Step 4: Put Your API Key into the .env File

1. Open the **.env** file in your project directory.
2. Find the line that starts with `GEMINI_API_KEY=`, and replace `YOUR_API_KEY` with your actual API key

---

#### Notes

- Keep your API key secure. Avoid sharing it publicly or embedding it directly in client-side code.
- Monitor your API usage in the Cloud Console to avoid exceeding quotas.
- For additional information, refer to the [Gemini API documentation](https://ai.google.dev/gemini-api/docs).

---
