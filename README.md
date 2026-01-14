# AI Job Application Assistant (n8n)

This n8n workflow automates the process of finding jobs, tailoring your resume, and writing cover letters.

## Features
- **Automated Job Search**: Scans Google Jobs (via SerpApi) for specific roles.
- **AI Personalization**: Uses **Google Gemini** to rewrite your resume summary and experience tailored to each job description.
- **Cover Letter Generation**: Writes a custom cover letter for each application.
- **organized Tracking**: Saves all opportunities and generated materials to Google Sheets.

## Setup Instructions

### 1. Prerequisites
- **n8n**: You must have n8n installed and running (locally or cloud).
- **SerpApi Key**: Sign up at [SerpApi](https://serpapi.com/) to get an API key.
- **Google Gemini API Key**: Get your key from [Google AI Studio](https://makersuite.google.com/app/apikey).
- **Google Cloud Console**: Set up a project with Google Sheets API enabled.

### 2. File Setup
1.  Navigate to the `assets` folder.
2.  Open `master_resume_sample.txt` and replace the content with your actual resume text. Alternatively, update the "Read Master Resume" node in the workflow to point to your own PDF/Doc file.

### 3. Import Workflow
1.  Open your n8n dashboard.
2.  Click **Workflows** -> **Import from File**.
3.  Select the `workflow.json` file from this project.

### 4. Configure Credentials
You will see several nodes with missing credentials. You need to set them up in n8n and link them to the nodes:
- **SerpApi**: Create a `Header Auth` or `Query Auth` credential with your API key (Header: `api_key` or Query param as configured in the node). *Note: The workflow uses Query parameters for the key by default, so you might just need to insert the key into the node parameters if not using a saved credential object.*
- **Google Gemini**: Create a `Google Gemini API` credential in n8n.
- **Google Sheets**: Follow n8n's guide to connect a Google Service Account or OAuth.

### 5. Google Sheets Setup
1.  Create a new Google Sheet.
2.  Add the following headers in Row 1:
    - **A**: Date
    - **B**: Company
    - **C**: Role
    - **D**: Source URL
    - **E**: Resume Text
    - **F**: Cover Letter
    - **G**: Status
3.  Copy the **Spreadsheet ID** from the URL (e.g., `https://docs.google.com/spreadsheets/d/YOUR_ID_HERE/edit`) and paste it into the **Save to Google Sheets** node.

## Usage
Because your default Node version isn't supported by n8n yet, use this command to run it:
```bash
/opt/homebrew/opt/node@22/bin/node node_modules/.bin/n8n
```

- **Manual Run**: Click "Execute Workflow" to run it immediately.
- **Daily Run**: The Schedule Trigger is set to run daily at 9 AM. Ensure the workflow is **Active**.

## Customization
- **Job Search Query**: Open the "Search Jobs" node and change the `q` parameter (e.g., "Product Manager Remote").
- **AI Model**: Open the "AI Tailor (Gemini)" node to switch models (e.g., gemini-pro vs others).
