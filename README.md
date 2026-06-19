# CodeJudge - Full-Stack Online Judge Platform

CodeJudge is a modern, premium web-based Online Judge platform. It supports user authentication, interactive dashboard panels, coding challenge workspaces with Monaco Editor integration, live standings lists, and automated evaluation of JavaScript, Python, C++, and Java submissions.

## 🚀 Key Features

*   **Authentication & Security**: JWT-based sessions, secure bcrypt password hashing, and admin role enforcement.
*   **Multi-Language Sandbox & Concurrency Queue**: Safely compiles and executes JS, Python, C++, and Java submissions. Employs a bounded in-memory concurrency queue (customizable via `MAX_CONCURRENT_RUNS`) to prevent resource starvation under concurrent load.
*   **Complexity & Naming Analysis**: Displays AI-based and offline fallback insights checking for optimal space/time efficiency, redundant loops, and descriptive variable names.
*   **Custom Input Drawer & Expected Verification**: Allows users to run custom inputs and dynamically compares them against database cases to render expected outputs.
*   **Contest Standings & Leaderboards**: Renders global rankings and contest performance metrics dynamically with no skips or duplicates.
*   **IDE Reset & Language Persistence**: Retains programming language preference globally across all challenges and supports editor templates reset.
*   **Premium Dark UI & Micro-animations**: Visually stunning dark mode interface with glassmorphic modals, custom sliders, and completion badges.

---

## 🛠️ Local Quickstart

Make sure you have [Docker](https://www.docker.com/) installed and running on your machine.

### Spin up the Stack

1.  **Build and start all services**:
    ```bash
    docker compose up --build -d
    ```

2.  **Seed the Database**:
    Once the backend container is running, seed the initial problems and contests database:
    ```bash
    docker exec -it codejudge-backend node scripts/seedProblems.js
    ```

3.  **Access the Platform**:
    Open [http://localhost](http://localhost) in your browser.
