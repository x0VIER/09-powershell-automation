# Lab 09: PowerShell Scripting for Windows Automation

## Overview

This lab focuses on developing practical PowerShell scripts to automate common Windows administration tasks. Participants will create scripts for user management, service control, and event log analysis, demonstrating their ability to streamline operations in a Windows environment.

## Technologies Used

*   Windows Operating System (Windows 10, Windows Server)
*   PowerShell 5.1 or PowerShell Core (7.x)
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Write PowerShell scripts to manage local user accounts and groups.
*   Control Windows services (start, stop, restart, query status).
*   Analyze Windows Event Logs for specific events or errors.
*   Utilize PowerShell cmdlets for system information retrieval.
*   Implement basic error handling and logging in PowerShell scripts.

## Lab Structure

```
.gitignore
README.md
scripts/
├── manage_users.ps1
├── service_controller.ps1
└── event_log_analyzer.ps1
```

## Setup Instructions

1.  **Windows Environment:** Ensure you have access to a Windows machine (physical or virtual) with PowerShell installed. PowerShell 5.1 is typically pre-installed on modern Windows versions. PowerShell Core can be installed for cross-platform capabilities.
2.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/09-powershell-automation.git
    cd 09-powershell-automation
    ```

## Lab Tasks

### Task 1: User Management Script

Develop `scripts/manage_users.ps1` that:

*   Accepts parameters for `Action` (e.g., `Create`, `Delete`, `List`), `Username`, and `Password`.
*   **Create:** Creates a new local user with a specified username and password, and adds them to the `Users` group.
*   **Delete:** Deletes a specified local user.
*   **List:** Lists all local user accounts.
*   Includes error handling for existing users, non-existent users, and invalid parameters.

### Task 2: Service Controller Script

Develop `scripts/service_controller.ps1` that:

*   Accepts parameters for `Service` name and `Action` (e.g., `Start`, `Stop`, `Restart`, `Status`).
*   **Start/Stop/Restart:** Performs the respective action on the specified Windows service.
*   **Status:** Reports the current status of the specified service.
*   Includes error handling for services not found or actions that fail.

### Task 3: Event Log Analyzer Script

Develop `scripts/event_log_analyzer.ps1` that:

*   Accepts parameters for `LogName` (e.g., `System`, `Application`, `Security`) and `EventType` (e.g., `Error`, `Warning`, `Information`).
*   Retrieves event log entries based on the specified criteria.
*   Filters events by a specific time range (e.g., last 24 hours).
*   Outputs a summary of the findings (e.g., count of events by type, top 5 event IDs).
*   (Optional) Exports the results to a CSV file.

## Expected Outcome

Successful completion of this lab will result in three functional PowerShell scripts that demonstrate practical Windows automation skills. The `README.md` should be updated with examples of how to run each script and their expected output.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

