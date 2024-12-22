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
2. Either:
   - **Select an existing project**.
   - **Create a new project**:
     - Click **New Project**.
     - Enter a project name and select an organization (if applicable).
     - Click **Create**.

---

### Step 3: Enable the Gemini API

1. In the **APIs & Services** section of the Cloud Console, go to **Library**.
2. Search for "Gemini" in the API library.
3. Click on the **Gemini API**.
4. Click the **Enable** button to activate the API for your project.

---

### Step 4: Create an API Key

1. Navigate to **APIs & Services > Credentials**.
2. Click **Create Credentials** and select **API Key**.
3. A new API key will be generated. Copy this key for later use.

---

### Step 5: Restrict Your API Key (Optional but Recommended)

1. In the **Credentials** page, find your API key in the list and click the **Edit (pencil icon)**.
2. Under **Key Restrictions**:
   - Set **Application restrictions** to limit the key to specific applications (e.g., HTTP referrers, IP addresses).
   - Set **API restrictions** to limit the key's access to only the Generative AI API (Gemini).
3. Save your changes.

---

### Step 6: Put Your API Key into the .env File

1. Open the **.env** file in your project directory.
2. Find the line that starts with `GEMINI_API_KEY=`, and replace `YOUR_API_KEY` with your actual API key

---

#### Notes

- Keep your API key secure. Avoid sharing it publicly or embedding it directly in client-side code.
- Monitor your API usage in the Cloud Console to avoid exceeding quotas.
- For additional information, refer to the [Gemini API documentation](https://ai.google.dev/gemini-api/docs).

---
