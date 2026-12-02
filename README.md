# RepoScope — Microsoft Repository Explorer

A Python command-line application that retrieves and displays public GitHub repositories for an organization using **Swytchcode's CLI and reusable GitHub API integrations**.

RepoScope explores how external API operations can be integrated into a Python application through a command-line tool, with structured JSON handling and automated repository information retrieval.

Originally developed as part of the Swytchcode PPI challenge, the project was subsequently extended through independent troubleshooting and a separate post-submission working copy.

## Features

- Accepts a GitHub organization name (defaults to `microsoft`).
- Allows users to specify the number of repositories to retrieve (1–30).
- Invokes the reusable Swytchcode method `github.repo.get`.
- Retrieves public repositories through GitHub's REST API.
- Displays repository information:
  - Full name
  - Description
  - Primary programming language
  - Stars
  - Forks
  - Open issues
  - GitHub URL

## Technology Stack

- **Language:** Python
- **Integration / API execution:** Swytchcode CLI
- **External API:** GitHub REST API
- **Core Python concepts:** Subprocess execution, JSON parsing, input handling

## Project Structure

```text
RepoScope/
├── .swytchcode/
│   └── integrations/
│       ├── manifest.json
│       └── GitHub/
│           └── github/
│               └── 1.1.4/
│                   ├── methods.json
│                   └── wrekenfile.yaml
├── app/
│   └── main.py
├── docs/
│   └── demo-script.md
├── post-submission-working-copy/
│   ├── .swytchcode/
│   ├── app/
│   ├── docs/
│   └── README.md
├── .gitignore
└── README.md
```

The repository preserves the original submitted implementation alongside a separate post-submission working copy.

## How It Works

1. The application collects the GitHub organization and desired repository count.
2. Python's `subprocess` module invokes the Swytchcode CLI.
3. Swytchcode executes the `github.repo.get` method.
4. The method sends a request to GitHub's organization repositories endpoint.
5. Python parses the returned JSON and displays the repository details.

The underlying API operation uses:

```text
GET /orgs/{org}/repos
```

The CLI command can also be executed independently:

```powershell
swy exec github.repo.get --input org=microsoft --param type=public --param per_page=5 --json
```

## Original Submission and Post-Submission Work

The repository contains two implementations for demonstrating the development and troubleshooting process.

### 1. Original submission

The original project is preserved in the repository root.

The initial demonstration investigates the GitHub integration and the effect of workspace-specific authentication.

Run these commands from the original RepoScope directory in the VS Code terminal:

**Step 1 — Inspect the API operation**

```powershell
swy exec github.repo.get --explain
```

**Step 2 — Run the Python application**

```powershell
python app/main.py
```

The original workspace did not have a connected GitHub account, so the live API execution was unsuccessful.

**Step 3 — Inspect authentication status**

```powershell
swy auth status
```

This demonstrates the workspace-specific authentication issue behind the failed execution.

### 2. Post-submission working copy

The separate working copy is located in:

```text
post-submission-working-copy/
```

It preserves the original application while providing a separately configured Swytchcode workspace for the post-submission demonstration.

The following commands reproduce the original local demonstration workflow.

Run these commands in Windows PowerShell:

**Step 4 — Copy the previously configured working environment**

```powershell
robocopy "$env:TEMP\RepoScope-auth-test" "C:\Github\RepoScope\RepoScope\post-submission-working-copy" /E /XD .git
```

This command uses a temporary test copy from the original development environment. It is specific to that machine and is not required when cloning the repository.

**Step 5 — Enter the working copy**

```powershell
cd "C:\Github\RepoScope\RepoScope\post-submission-working-copy"
```

**Step 6 — Execute the GitHub integration directly**

```powershell
swy exec github.repo.get --input org=microsoft --param type=public --param per_page=5 --json
```

**Step 7 — Run the Python application**

```powershell
python app/main.py
```

The working copy previously completed a successful live execution and retrieved public Microsoft repositories.

## Setting Up a Fresh Environment

### Requirements

- Python 3.12 or later
- Swytchcode CLI installed and available on `PATH`
- A Swytchcode account
- A GitHub account authorized through Swytchcode

### 1. Clone the repository

```powershell
git clone https://github.com/urveebettadapur/RepoScope.git
cd RepoScope
```

### 2. Initialize Swytchcode

```powershell
swy init
```

### 3. Retrieve the GitHub integration

```powershell
swy get GitHub
```

### 4. Add the repository-listing method

```powershell
swy add method github.repo.get
```

### 5. Connect GitHub

```powershell
swy auth connect github
swy auth status
```

Complete the browser authorization flow. Each user must authorize their own GitHub account.

### 6. Run the application

```powershell
python app/main.py
```

Enter an organization name and repository count when prompted.

**Note:** The original and post-submission folders can have separate Swytchcode workspace configurations. Authentication is workspace-specific; a successful connection in one workspace does not automatically authenticate another.

## Integration Configuration

The GitHub integration bundle includes:

- `manifest.json` — integration metadata and endpoint configuration.
- `methods.json` — registered method information.
- `wrekenfile.yaml` — API operation definition.

The integration maps `github.repo.get` to GitHub's public organization repositories endpoint.

The downloaded manifest declared the production endpoint as:

```text
https://api.github.com
```

The sandbox endpoint was empty. This was investigated during the original development and troubleshooting process.

The local `.swytchcode/tooling.json` and workspace configuration files are machine-specific and excluded from the shared repository.

## What I Explored and Learned

- Initializing and configuring a Swytchcode project.
- Discovering and retrieving reusable API integrations.
- Understanding Wrekenfile definitions and method catalogues.
- Invoking external API operations through a CLI.
- Integrating CLI execution into a Python application using `subprocess`.
- Parsing structured JSON responses.
- Diagnosing workspace-specific authentication and configuration issues.
- Preserving the original submission while maintaining a separate post-submission working copy.

## Limitations

- RepoScope is a command-line demonstration, not a hosted web application.
- It retrieves public repositories only.
- Live execution depends on Swytchcode availability, workspace configuration, and valid GitHub authorization.
- Authentication credentials are not included in the repository.
- The previously successful live execution was environment-specific; fresh installations must complete their own authentication and configuration.

## Security

- Never commit OAuth tokens, API keys, passwords, or other credentials.
- Local workspace and authentication configuration files are excluded through `.gitignore`.
- Each user must establish their own Swytchcode and GitHub authorization.

## Author

**Urvee .S. Bettadapur**

Developed as an independent Python project, initially undertaken as part of the Swytchcode PPI challenge.