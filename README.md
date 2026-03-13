# Smart AI Student Performance System

A comprehensive academic analytics platform with AI predictions, multi-language support, and advanced security.

## Local Development Setup

1. **Prerequisites**:
   - Node.js (v18 or higher)
   - npm or yarn

2. **Installation**:
   ```bash
   npm install
   ```

3. **Environment Variables**:
   Create a `.env` file in the root directory and add your credentials:
   ```env
   GEMINI_API_KEY=your_api_key_here
   GOOGLE_CLIENT_ID=your_google_id
   GOOGLE_CLIENT_SECRET=your_google_secret
   APP_URL=http://localhost:3000
   ```

4. **Run the App**:
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:3000`.

## Tech Stack
- **Frontend**: React, Tailwind CSS, Recharts, Framer Motion
- **Backend**: Node.js, Express, SQLite
- **AI**: Google Gemini API
- **Security**: Custom WAF & OAuth 2.0
