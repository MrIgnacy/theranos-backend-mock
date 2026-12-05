# theranos-meapi-mock

Local Flask HTTP mock server paired with a Tkinter desktop control panel for testing client requests, patient profile updates, and lab panel responses across `/meapi/...` and `/meapi/v5/...` endpoints.

## About the Project

The project runs a lightweight HTTP mock backend on `0.0.0.0:5000` inside a background thread while providing a desktop interface built with `tkinter` and `ttk`. It lets you edit patient details, send profile payloads via HTTP `POST`, manage lab result entries, and inspect the generated JSON responses without needing a live external backend.

## Key Capabilities

* **Mock API Endpoints (`GET` and `POST`)**: Exposes `/meapi/<endpoint>` and `/meapi/v5/<endpoint>` routes along with a catch-all fallback handler for unmapped paths.
* **Patient Data & Order Management**: Edit patient fields (`FirstName`, `LastName`, `PatientId`, `EmailAddress`, `Dob`, `Sex`), order name, and target `POST` URL directly from the UI.
* **Outbound Profile Sending & JSON Preview**: Sends patient payloads as JSON to a configurable target URL and displays responses or lab result JSON in the preview tab.
* **Lab Result Entries**: Add, view, and remove lab items (`Parameter`, `Value`, `Unit`, `Range`, `State`, `Notes`) persisted locally to a JSON database file.

## Project Structure

* `backend_1.0.py` — Flask routes, atomic JSON persistence helpers, and the Tkinter desktop application.
* `README.md` — Project documentation and setup notes.
* `.gitignore` — Ignores Python artifacts, virtual environments, and local runtime database files.
* `LICENSE` — MIT license file.

## Requirements

* Python 3.10+ (with `tkinter` available)
* `flask`

Install dependencies:

```bash
pip install flask
