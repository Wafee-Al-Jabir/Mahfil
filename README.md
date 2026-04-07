# YouTube Clone

This is a YouTube clone application built with Next.js, React, and MongoDB.

## Features

- User authentication (Sign In / Sign Up)
- Displaying a list of videos fetched from a MongoDB database
- Responsive design with a dynamic header and sidebar
- Dark mode toggle
- Video playback (placeholder for now, will integrate actual video player)

## Technologies Used

- Next.js (App Router)
- React
- Tailwind CSS
- Shadcn/ui
- MongoDB
- Mongoose
- Lucide React Icons

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- MongoDB instance (local or cloud-based like MongoDB Atlas)

### Installation

1.  **Clone the repository:**
    \`\`\`bash
    git clone <repository-url>
    cd youtube-clone
    \`\`\`
2.  **Install dependencies:**
    \`\`\`bash
    npm install
    # or
    pnpm install
    \`\`\`
3.  **Set up environment variables:**
    Create a `.env.local` file in the root of your project and add the following:
    \`\`\`
    MONGODB_URI=your_mongodb_connection_string
    JWT_SECRET=your_jwt_secret_key
    \`\`\`
    -   Replace `your_mongodb_connection_string` with your MongoDB connection URI (e.g., `mongodb://localhost:27017/youtubeclone` or your MongoDB Atlas URI).
    -   Replace `your_jwt_secret_key` with a strong, random string. You can generate one using `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.

4.  **Seed the database (optional but recommended):**
    To populate your database with some initial video data, run the seed script:
    \`\`\`bash
    node scripts/seed-videos.js
    \`\`\`

5.  **Run the development server:**
    \`\`\`bash
    npm run dev
    # or
    pnpm dev
    \`\`\`

    Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Project Structure

-   `app/`: Next.js App Router pages and API routes.
    -   `api/`: API routes for authentication and video data.
    -   `layout.tsx`: Root layout for the application.
    -   `page.tsx`: Main home page displaying videos.
    -   `signin/page.tsx`: Sign-in page.
    -   `signup/page.tsx`: Sign-up page.
-   `components/`: Reusable React components, including Shadcn/ui components and custom components like YouTube logos.
-   `lib/`: Utility functions and MongoDB connection.
-   `models/`: Mongoose schemas for User and Video.
-   `public/`: Static assets like images and SVGs.
-   `scripts/`: Scripts for database seeding.
-   `styles/`: Global CSS.
-   `hooks/`: Custom React hooks.

## Future Enhancements

-   Implement full video playback with a dedicated video player page.
-   Add user profiles and channel pages.
-   Implement video upload functionality.
-   Add comments and likes/dislikes.
-   Improve search and filtering capabilities.
-   Integrate with a third-party authentication provider (e.g., Google, GitHub).
-   Implement session management for persistent user login.
-   Add input validation and password confirmation for auth forms.
\`\`\`

\`\`\`
