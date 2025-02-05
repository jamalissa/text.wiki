# Introduction

# Overview (Was GRPC Macht)

# Functionality

# Frontend Architecture

### OMA-ML Assistant Frontend (Blazor Component)

#### Overview

The **OMA-ML Assistant** frontend is a **Blazor** component designed to provide a chatbot interface within a web application. Built using **MudBlazor**, this component integrates with a backend AI assistant to facilitate conversations with users in real time.

#### Features

- **Floating Chat Button**: A floating action button (FAB) toggles the chat window open or closed.
- **Chat Window**: Displays messages between the user and the chatbot in a structured format.
- **Typing Indicator**: Shows an animation when the assistant is responding.
- **Link Recognition**: Detects and formats URLs into clickable links.
- **Auto-Scrolling**: Keeps the chat scrolled to the latest message.
- **Keyboard Support**: Pressing *Enter* sends a message.
- **State Management**: Handles chat history, input control, and UI updates.

#### Implementation Details

- **UI Framework**: Uses **MudBlazor** for styling and components.
- **State Management**: Utilizes Blazor’s component state and event handlers.
- **JavaScript Interop**: Calls JavaScript to handle UI interactions like auto-scrolling.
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

#### Code Structure

- **State Variables**:
  - `isChatOpen`: Controls visibility of chat.
  - `currentMessage`: Stores user input.
  - `isTyping`: Shows chatbot is processing a response.
- **Methods**:
  - `ToggleChat()`: Opens/closes the chat.
  - `SendMessage()`: Sends messages, manages chat state, and retrieves responses from the backend.
  - `HandleEnterKey()`: Detects the Enter key to send messages.
  - `SplitMessageIntoParts()`: Parses and formats links in messages.

#### API Interaction

- The chat history and user messages are sent to the backend using an API client (`IApiClient`).
- Receives responses from the chatbot and updates the UI accordingly.
- Handles server delays and exceptions to improve user experience.

#### Future Enhancements

- **Real-time WebSocket Integration**: Replace API polling with real-time streaming.
- **User Authentication Support**: Link chat history to user accounts.
- **UI Customization**: Allow users to change themes or layouts.
- **Rich Media Support**: Enable images, file uploads, or multimedia responses.

This component provides a robust foundation for AI-assisted conversations within a Blazor-based web application. Its modular and scalable design allows for easy enhancements and integration with various backend AI services.



# Backend Architecture

