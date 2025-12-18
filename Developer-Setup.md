This document provides instructions for setting up the development environment for the WarrantyBee Web Application.

## API Setup

The WarrantyBee Web Application relies on the WarrantyBee API for its backend functionality. Before setting up the web application, ensure you have the API set up and running locally.

Please refer to the API's developer setup guide:
[**WarrantyBee.API Developer Setup**](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Developer-Setup)

## 1. Prerequisites

Before you begin, ensure you have the following software installed on your system.

### Verifying Existing Installations

You can check if you already have the required tools by running the following commands in your terminal:

-   **To check for Node.js:**
    ```bash
    node -v
    ```
    Ensure the version is `v20.19.5` or compatible.

-   **To check for npm:**
    ```bash
    npm -v
    ```
    Ensure the version is `10.8.2` or compatible.

-   **To check for Git:**
    ```bash
    git --version
    ```
    If Git is installed, you will see the version number.

### Installation Instructions

If any of the prerequisites are not installed or are outdated, please follow these instructions:

-   **Node.js (v20.19.5) and npm (v10.8.2):**
    Download and install Node.js from the [official Node.js website](https://nodejs.org/en/download/). The installer typically includes npm. It is recommended to download the LTS version.
    To ensure you have the specific versions required, you might consider using a Node Version Manager (NVM) like [nvm-windows](https://github.com/coreybutler/nvm-windows) for Windows or [nvm](https://github.com/nvm-sh/nvm) for macOS/Linux.
    
    Using nvm-windows:
    ```bash
    nvm install 20.19.5
    nvm use 20.19.5
    # To update npm if necessary
    npm install -g npm@10.8.2
    ```

-   **Git:**
    Download and install Git from the [official Git website](https://git-scm.com/downloads). Follow the installation wizard, accepting the default options is usually sufficient.

## 2. IDE Setup (VS Code)

We highly recommend using Visual Studio Code (VS Code) for developing the WarrantyBee Web Application due to its excellent support for frontend development.

1.  **Download VS Code:** If you don't have it, download VS Code from the [official website](https://code.visualstudio.com/).
2.  **Install Recommended Extensions:**
    -   **Vue Language Features (Volar):** This extension (`Vue.volar`) provides full IDE support for Vue 3, including syntax highlighting, IntelliSense, and more. Install it from the VS Code Extensions Marketplace.
    -   Alternatively, if you are working with an older Vue 2 project, you might consider the `Vetur` extension, but `Volar` is preferred for Vue 3.
    -   **ESLint:** (`dbaeumer.vscode-eslint`) For code linting and maintaining code quality.
    -   **Prettier - Code formatter:** (`esbenp.prettier-vscode`) For consistent code formatting.

## 3. Local Development Build

To start the local development server with hot-reloading:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/WarrantyBee.Web.git
    cd WarrantyBee.Web
    git checkout develop
    ```
    (Replace `your-username` with the actual repository URL)

2.  **Download and Place `.env` File:**
    Before proceeding, ensure you have downloaded the [`.env`](https://drive.google.com/uc?export=download&id=1_YdMmS9DchRh8Wgfkk0krnsn942ooLiv) file and placed it in the root directory of your cloned project. This file contains essential environment variables for the application to run.

3.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run in Watch Mode:**
    Open your command prompt or PowerShell in the root project directory and execute:
    ```bash
    npm run dev-build
    ```
    This command will build the application and watch for any changes, automatically recompiling as you modify files. The application will be served locally, typically accessible via a URL provided in the console output.

## 4. IIS Configuration (for local testing/deployment)

For local testing or deployment, you can configure Internet Information Services (IIS) to serve the built application.

### Enabling IIS

If IIS is not already enabled on your Windows machine:

1.  Go to `Control Panel` -> `Programs` -> `Turn Windows features on or off`.
2.  Check `Internet Information Services` and expand it.
3.  Ensure `Web Management Tools` and `World Wide Web Services` are checked. For `World Wide Web Services`, at least check `Common HTTP Features`, `Application Development Features` (e.g., ASP.NET, WebSocket Protocol if needed), and `Security`.
4.  Click `OK` and wait for the installation to complete.

### Installing IIS URL Rewrite Module

This module is often necessary for single-page applications to handle routing correctly.

1.  Download the URL Rewrite module from the [official Microsoft IIS website](https://www.iis.net/downloads/microsoft/url-rewrite) or search for "IIS URL Rewrite module" online.
2.  Run the downloaded installer and follow the on-screen instructions.

### Creating an IIS Binding and Permissions

1.  **Build the application for production:**
    First, ensure you have a production build of your application. In your project root, run:
    ```bash
    npm run dev-build
    ```
    This will create a `dist` folder in your project root containing the optimized build.

2.  **Open IIS Manager:**
    Search for "IIS Manager" in the Windows Start Menu and open it.

3.  **Add a new Website:**
    -   In the "Connections" pane, expand your server, then right-click on "Sites" and select "Add Website...".
    -   **Site name:** `WarrantyBee-Dev`
    -   **Physical path:** Browse to and select your project's `dist` folder (e.g., `d:\WarrantyBee.Web\dist`).
    -   **Binding:**
        -   **Type:** `http`
        -   **IP address:** `All Unassigned`
        -   **Port:** `80` (or any other available port, e.g., 8080)
        -   **Host name:** `warrantybee-dev.com`
    -   Click `OK`.

4.  **Configure Permissions for `dist` directory:**
    -   Navigate to your project's `dist` folder in File Explorer.
    -   Right-click the `dist` folder, select `Properties`, then go to the `Security` tab.
    -   Click `Edit...`, then `Add...`.
    -   In the "Enter the object names to select" field, type `IIS_IUSRS` and click `Check Names`, then `OK`.
    -   With `IIS_IUSRS` selected, grant `Read & execute`, `List folder contents`, and `Read` permissions. Also, add `IUSR` and grant similar permissions if necessary for anonymous authentication.
    -   Follow the above steps to give permission to `IUSRS` 
    -   Click `OK` to apply changes.

5.  **Modify Hosts File:**
    To resolve `warrantybee-dev.com` to your local machine:
    -   Open Notepad or your preferred text editor **as an administrator**.
    -   Open the hosts file located at `C:\Windows\System32\drivers\etc\hosts`.
    -   Add the following line at the end of the file:
        ```
        127.0.0.1   warrantybee-dev.com
        ```
    -   Save the hosts file.

Now, you should be able to access your local WarrantyBee Web Application by navigating to `http://warrantybee-dev.com` in your web browser.