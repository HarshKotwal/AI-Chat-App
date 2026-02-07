# 🤖 AI Chat App – Browser-Based AI Assistant

AI Chat App is a modern, browser-based chat application that allows users to interact with an AI assistant in real time. The app runs entirely on the client side and uses an injected AI runtime to generate responses without requiring a custom backend.

## Features

- Real-time AI chat interface
- Automatic AI readiness detection
- Smooth auto-scrolling chat experience
- User and AI message separation
- Loading indicators while AI responds
- Keyboard support (Enter to send)
- Responsive and modern UI design
- Fully client-side execution

## Tech Used

- React (Vite)
- JavaScript (ES6+)
- Tailwind CSS
- Puter AI (browser-injected AI runtime)

## How It Works

1. AI Initialization  
   The app continuously checks for the availability of `window.puter.ai.chat`. Once detected, the AI is marked as ready.

2. User Input  
   Users type messages into the input field and send them via the Send button or Enter key.

3. AI Processing  
   Messages are sent directly to the Puter AI runtime from the browser without a backend server.

4. Response Rendering  
   AI responses are displayed in a chat-style interface with loading indicators and automatic scrolling.

## Current Status

Fully functional client-side AI chat application.

- AI readiness detection works correctly
- Messages are exchanged in real time
- Loading and error states are handled
- Clean and responsive UI implemented

This project currently focuses on frontend architecture and AI interaction. Backend features such as authentication, persistence, or multi-user support are not implemented yet.

## Live Demo

**Check This Out:** https://puter.com/app/ai-chat-app-7

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Author

Harsh Kotwal

- GitHub: https://github.com/HarshKotwal
- LinkedIn: https://www.linkedin.com/in/harshkotwal07/
