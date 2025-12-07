# Contribution Guidelines

We welcome contributions to WarrantyBee! To ensure a smooth collaboration process, please follow these guidelines.

## How to Contribute

1.  **Fork the Repository:** Start by forking the `WarrantyBee.Web` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/your-username/WarrantyBee.Web.git
    cd WarrantyBee.Web
    ```
3.  **Create a New Branch:** For each new feature or bug fix, create a new branch from develop branch. Use descriptive branch names (e.g., `feature/add-dark-mode`, `bugfix/login-issue`).
    ```bash
    git checkout develop
    git checkout -b feature/your-feature-name
    ```
4.  **Make Your Changes:** Implement your changes, ensuring they adhere to the project's coding style and conventions.
    -   **Code Style:** Follow existing patterns in the codebase. Use ESLint and Prettier to automatically format your code.
    -   **Tests:** Write unit and/or end-to-end tests for new features and bug fixes.
    -   **Documentation:** Update relevant documentation for any new features or significant changes.
5.  **Commit Your Changes:** Write clear, concise commit messages.
    ```bash
    git add .
    git commit -m "Add new feature #<issue_id>"
    ```
6.  **Push to Your Fork:** Push your local branch to your forked repository on GitHub.
    ```bash
    git push origin feature/your-feature-name
    ```
7.  **Create a Pull Request (PR):**
    -   Go to the original `WarrantyBee.Web` repository on GitHub.
    -   You should see a prompt to create a new Pull Request from your recently pushed branch.
    -   Provide a detailed description of your changes in the PR, including:
        -   What problem does this PR solve?
        -   How has it been tested?
        -   Any relevant screenshots or GIFs for UI changes.
    -   Ensure all CI/CD checks pass.

### Reporting Bugs

If you find a bug, please open an issue on the [GitHub Issues page](ISSUES.md). Provide a detailed description of the bug, steps to reproduce it, expected behavior, and your environment details.

### Suggesting Enhancements

We welcome suggestions for new features or improvements. Please open an issue on the [GitHub Issues page](ISSUES.md) and describe your idea.