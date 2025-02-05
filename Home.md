# Introduction

The Chatbot Component is a backend service that facilitates natural language understanding and response generation using gRPC. It integrates a vector database for retrieval and a language model (LLM) for generation, enhancing contextual awareness in chatbot applications. The system is containerized using Docker

# Overview (Was GRPC Macht)

# Functionality

# Frontend Architecture

#### Features

- **Floating Chat Button**: A floating action button (FAB) toggles the chat window open or closed.
- **Chat Window**: Displays messages between the user and the chatbot in a structured format.
- **Typing Indicator**: Shows an animation when the assistant is responding.
- **Link Recognition**: Detects and formats URLs into clickable links.
- **Auto-Scrolling**: Keeps the chat scrolled to the latest message.

#### Implementation Details

- **UI Framework**: Uses **MudBlazor** for styling and components.
- **State Management**: Utilizes Blazor’s component state and event handlers.
- **JavaScript Interop**: Calls JavaScript to handle auto-scrolling.
- **Backend Communication**: Sends user messages and chat history to the backend API for processing.
- **Regex Processing**: Parses messages to detect links and format them properly.

#### UI Components

1. **Floating Action Button (FAB)**

   - Toggles the chat window.
   - Uses `MudFab` with Material icons (`Chat` and `Close`).

2. **Chat Window (MudPopover & MudPaper)**

   - **Header**: Displays the assistant name and a minimize button.
   - **Message List**:
     - Renders messages from the chatbot and user.
     - Formats URLs within messages as clickable links.
   - **Input Area**:
     - `MudTextField` for text input.
     - `MudIconButton` (Send) to submit messages.
     - Handles *Enter* key for quick message sending.

#### API Interaction

- The chat history and user messages are sent to the backend using `IApiClient`.
- Receives responses from the chatbot and updates the UI accordingly.
- Handles server delays and exceptions to improve user experience.


# Backend Architecture

