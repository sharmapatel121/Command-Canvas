# Command-Canvas

**An interactive command environment unifying workspace management, agent task execution, and real-time user interaction.**

Command-Canvas is a powerful application designed to create an unified and highly interactive environment where users can manage their workspace, define complex tasks for autonomous agents, and interact with the environment in real time via custom commands and keyboard shortcuts. It bridges the gap between high-level task planning and direct execution, providing a dynamic interface for development and command execution.

## Features

### Workspace and State Management
*   **Workspace Editing:** Ability to manage and modify the workspace content in real time through integrated core state management (`workspace_edit.ts`, `core/workspace_edit.ts`).
*   **System State Tracking:** Sophisticated systems for persisting and processing application state, including context management and data resolution.
*   **Schema Resolution:** Structured system for defining and resolving command and data schemas.

### Agent and Command Execution
*   **Agent Task Execution:** The core ability to delegate and execute tasks using integrated planning agents (`trigger_command.ts`, `command_runner.ts`).
*   **Command Runner:** Efficient mechanism for executing user commands and facilitating complex execution workflows.
*   **Plugin and API Integration:** Dedicated interfaces for interacting with external platforms and prompt-based coding agents.

### Real-time Interaction
*   **Keyboard Shortcut Integration:** Mechanisms to facilitate rapid task execution using customized keyboard bindings (`use_keyboard_shortcuts.ts`, `keyboard_builder.ts`).
*   **Real-time Presence:** Features for visualizing and managing the real-time presence and state of the system elements.
*   **Interactive Dashboard:** Components to display relevant data and navigation, such as dynamic tables and breadcrumbs, fostering interactive navigation.

### Utility and System Features
*   **File and Data Analysis:** Utilities for analyzing file content and managing potential dependencies (`html_analyzer.ts`, `copy_lines_command.ts`).
*   **Error Handling and Rate Limiting:** Robust error processing (`error_processor.ts`) and handling of system load limits (`rate_limit_handling.ts`).
*   **Artifact Management:** Utilities to wait for system artifacts and convert task results seamlessly into a user-accessible format (`wait_for_artifacts.ts`, `plugin_converter.ts`).

## Installation

The project is containerized and run using Docker for simple setup.

### Prerequisites

*   Docker

### Setup Instructions

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/sharmapatel121/Command-Canvas.git
    cd Command-Canvas
    ```

2.  **Build and Run the Application:**
    Use the provided `Dockerfile` to build the environment and execute the application.
    ```bash
    docker build -t command-canvas .
    docker run -d --name command-canvas command-canvas
    ```

3.  **Configuration:**
    Configuration for operational parameters is managed via environment-specific data files (e.g., `config_data.yaml`, `system_prompt.yaml`). Ensure these files are correctly structured before execution.

## Core System Overview

Command-Canvas acts as a central nervous system connecting structured data (workspace configuration), intelligent agents (task execution), and direct human interaction.

At its heart are interconnected modules that handle:

1.  **State Management:** Defining and resolving the application's dynamic state and workspace structure.
2.  **Input Handling:** Capturing and routing real-time inputs, whether via human input or rapid keyboard actions.
3.  **Command & Agent Orchestration:** Running defined commands, utilizing external tools, and managing the lifecycle of AI-driven agent tasks.
4.  **Presentation Layer:** Rendering the state and output clearly through interactive components.