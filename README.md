# Invoice Recovery Case Tracker

## Overview
The Invoice Recovery Case Tracker is a web application designed to help users manage and track invoice recovery cases efficiently. It provides a user-friendly interface for creating, viewing, and updating cases, ensuring that all relevant information is easily accessible.

## Tech Stack
- **Frontend**: React, TypeScript
- **Backend**: Node.js, Express, TypeScript
- **Database**: [Specify your database, e.g., MongoDB, PostgreSQL]
- **Styling**: [Specify your styling framework, e.g., CSS, Tailwind CSS]

## Project Structure
```
invoice-recovery-case-tracker
├── frontend
│   ├── src
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
├── backend
│   ├── src
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
└── README.md
```

## Setup Instructions

### Frontend
1. Navigate to the frontend directory:
   ```
   cd frontend
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Start the frontend application:
   ```
   npm start
   ```

### Backend
1. Navigate to the backend directory:
   ```
   cd backend
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Start the backend application:
   ```
   npm start
   ```
   or
   ```
   ts-node src/server.ts
   ```

## Environment Variables
Make sure to create `.env` files in both the frontend and backend directories with the necessary environment variables. 

### Database Schema
The database schema is defined in the backend. Please refer to the backend README for SQL commands to create the necessary tables.

## Usage
- Use the Dashboard to navigate through the application.
- Create new cases using the CaseForm component.
- View and manage existing cases in the CaseList component.
- Access detailed information and update cases in the CaseDetail component.
- Configure application settings in the Settings page.

## Contribution
Feel free to fork the repository and submit pull requests for any improvements or bug fixes. 

## License
This project is licensed under the [Specify your license, e.g., MIT License].