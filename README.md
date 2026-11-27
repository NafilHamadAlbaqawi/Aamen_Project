# Aamen (آمن)

**AI-Powered Chrome Extension for Terms and Conditions Analysis and Saudi PDPL Compliance**

## About the Project

Aamen is our graduation project, developed to help users understand the Terms and Conditions and Privacy Policies of websites more easily.

Most websites have long policies that can be difficult to read and understand. Many users agree to these policies without knowing what information is collected or how their personal data might be used.

Our idea was to develop a Chrome extension that uses Artificial Intelligence (AI) to read these policies, summarize the important information, identify possible privacy risks, and check them against Saudi Arabia's Personal Data Protection Law (PDPL).

The extension also gives each policy a safety rating based on the risks found and the user's privacy preferences.

Aamen supports both English and Arabic.

## Main Features

**1. AI Policy Summarization**

Aamen uses AI to analyze website Terms and Conditions and Privacy Policies. It provides a shorter summary so users can understand the main points without reading the entire document.

**2. Risk Detection**

The system identifies clauses that may involve privacy risks, such as personal data sharing, tracking, and data collection.

**3. Safety Rating**

After analyzing a policy, Aamen gives it one of three safety ratings:

- Safe
- Moderate
- High Risk

The rating helps users understand the overall level of risk in the policy.

**4. Saudi PDPL Checking**

Aamen compares relevant parts of the policy with references from the Saudi Personal Data Protection Law (PDPL). This helps users identify possible privacy compliance concerns.

**5. User Preferences**

Users can choose their privacy preferences based on what they are comfortable accepting. These preferences are saved and considered during future analyses.

**6. English and Arabic Support**

The extension supports both English and Arabic, allowing users to change the language of the interface and analysis results.

**7. Analysis Caching**

Aamen uses SQLite to save previous analysis results. When the same analysis is requested again with the same settings, the system can reuse the saved result instead of making another AI request.

**8. PDF Analysis**

Users can import PDF documents containing Terms and Conditions or Privacy Policies and analyze their content using Aamen.

**9. Ask Aamen**

This feature allows users to ask questions about a policy they have analyzed. It helps them understand specific parts of the document in more detail.

## Technologies Used

We used the following technologies to develop the project:

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | Communication between the extension and backend |
| JavaScript | Chrome extension functionality |
| HTML and CSS | Extension interface and design |
| OpenAI API | AI analysis, summaries, and questions |
| SQLite | Saving user preferences and analysis results |
| Google Chrome | Running the extension |
| VS Code | Development and testing |

## Project Structure

The project is divided into four main folders:

| Folder | Description |
|---|---|
| `extension/` | Contains the Chrome extension files, including the popup interface, background service worker, and content script. |
| `backend/` | Contains the FastAPI server, AI analysis, PDPL checking, user preferences, and SQLite database code. |
| `tests/` | Contains the test files used to check the different project features and integration. |
| `docs/` | Contains project documentation, testing reports, screenshots, and integration details. |

The main backend file is `backend/main.py`, and the Chrome extension configuration is in `extension/manifest.json`.

## How to Run Aamen

### 1. Requirements

Before running the project, make sure the following are installed:

- Python 3.12 or newer
- Google Chrome
- Visual Studio Code
- Python extension for VS Code
- Required Python libraries
- An OpenAI API key
- An internet connection for AI analysis

Node.js 18 or newer is also required for the JavaScript service worker tests.

### 2. Backend Setup

1. Download the project from GitHub.
2. Extract the project folder.
3. Open the folder in VS Code.
4. Create a Python virtual environment.
5. Install the required Python libraries from `backend/requirements.txt`.
6. Configure the OpenAI API key on the computer running the backend.
7. Start the FastAPI server.

To install the required Python libraries, use:

```bash
pip install -r backend/requirements.txt
```

To start the backend, use:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Once the server is running, open:

http://127.0.0.1:8000/health

If the server is working, a JSON response will appear with the service status.

The API documentation can also be viewed at:

http://127.0.0.1:8000/docs

**Important:** The OpenAI API key must be configured using the `OPENAI_API_KEY` environment variable.

### 3. Installing the Chrome Extension

1. Open Google Chrome.
2. Go to `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the `extension` folder from the project.
6. The Aamen extension should appear in Chrome.
7. Pin the extension to the browser toolbar.

The default backend address is:

`http://127.0.0.1:8000`

If the backend is running on another computer, its address can be changed through the extension's Server Settings.

### 4. Using Aamen

After installing the extension and starting the backend:

1. Open a website containing Terms and Conditions or a Privacy Policy.
2. Click the Aamen extension icon.
3. Select **Analyze this page**.
4. The extension reads the available policy text and sends it to the backend.
5. The backend processes the text using AI and checks relevant privacy issues against PDPL references.
6. The results are displayed in the extension, including the summary, risks, and safety rating.

Users can also change their privacy preferences, switch between English and Arabic, paste policy text manually, import a PDF, or ask questions using Ask Aamen.

## Testing

During development, we divided the project into different work packages (WPs). Each work package focused on a specific part of the system.

We tested the backend, Chrome extension, AI analysis, PDPL checking, preferences, caching, and the connection between the different components.

We also performed integration tests to check how the extension and backend work together.

The testing files can be found in the `tests/` folder.

Some important testing documents are:

- `docs/WP8-integration.md` — System integration.
- `docs/WP9-testing.md` — AI analysis evaluation.
- `tests/wp8_e2e/README.md` — Browser testing instructions.

### AI Evaluation

For WP9, we evaluated the analysis using a dataset of 10 documents with expected results.

The purpose was to check whether the system could identify the correct level of risk without rating policies too strictly or too leniently.

The evaluation dataset is located in:

`tests/wp9_eval/corpus.json`

The evaluation scripts and previous results are also included in the project.

## Database

Aamen uses SQLite to store user preferences and cached analysis results.

The database is located in:

`backend/database/aamen.sqlite3`

The system can create the database automatically when needed.

We chose SQLite because it is simple to use and does not require a separate database server for our project.

## Project Limitations

Although Aamen provides useful information about website policies, there are some limitations.

The accuracy of the results depends on the policy text and the AI model. Some websites may also prevent the extension from reading their policy content correctly.

PDF analysis works with documents containing extractable text, but scanned documents may not be read correctly.

The PDPL checking feature is intended to help users understand possible compliance issues. It is not an official legal assessment.

## Future Improvements

There are several improvements that could be added to Aamen in the future, such as supporting more languages, improving the accuracy of risk detection, supporting scanned PDF documents, and expanding the privacy law checking feature to include other countries.

## Project Team

Aamen was developed as part of **CS-489 Senior Project II**.

**Team Members:**
- Ahmed Abukadra
- Abdullah Alasker
- Nafil Albaqawi
- Johar Ali
- Mazen Muhalhil

**Project Supervisor:** Dr. Saeed AlQarni

## Conclusion

Through this project, we wanted to make Terms and Conditions and Privacy Policies easier for people to understand.

Aamen combines AI analysis, risk detection, Saudi PDPL checking, and user privacy preferences in one Chrome extension.

Our main goal was to create a tool that helps users become more aware of how websites handle their personal information before they agree to the terms.
