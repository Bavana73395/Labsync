# LabSync - Real-time Lab Management System

LabSync is a real-time dashboard for monitoring and managing laboratory vacancies. It features an integrated AI ChatBot that allows administrators to book labs, reset statuses, and manage maintenance via natural language.

## Key Features
* **Real-time Dashboard**: Live updates of lab occupancy and timing using Firebase Firestore.
* **AI Controller**: GPT-4o-mini powered chatbot for automated lab management.
* **Multi-state Tracking**: Support for `available`, `occupied`, and `maintenance` statuses.
* **Instant Booking**: Automatic extraction of lab names and time durations from user input.

## Tech Stack
* **Frontend**: React, Framer Motion, Lucide React.
* **Database**: Google Firebase Firestore.
* **AI**: OpenAI API.

## Setup Instructions
1. Clone the repository.
2. Install dependencies: `npm install`.
3. Configure your Firebase credentials in `src/firebase.ts`.
4. Add your OpenAI API key in `src/components/ChatBot.tsx`.
5. Start the app: `npm run dev`.