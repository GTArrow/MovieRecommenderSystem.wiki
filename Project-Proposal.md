# 🎬 Movie Recommender System - Project Proposal

## Motivation

Finding the right movie to watch can be overwhelming with the vast number of options available on streaming platforms. Traditional recommendation systems rely on past interactions, making them ineffective for new users who lack viewing history (cold-start problem) or when data is sparse. As a result, users often receive generic suggestions that don’t match their tastes, leading to frustration and decision fatigue.

This project addresses these issues by building a **web-based movie recommendation system** that integrates a **Large Language Model (LLM) via API calls** to provide intelligent, personalized suggestions. Unlike traditional methods, LLMs can infer user preferences from minimal input, making recommendations more flexible and adaptive. By allowing users to interact naturally with the system—whether describing their favorite genres or asking for similar movies—the platform makes discovery more engaging and intuitive.

Our target users are **movie lovers seeking personalized recommendations** without needing a long watch history. Whether they’re casual viewers looking for quick suggestions or users exploring niche genres, this system will provide an easy-to-use interface to register, set preferences, and explore tailored recommendations.

## Objective
This project aims to develop a **web-based movie recommendation system** that offers personalized movie suggestions using LLM-powered recommendations and API-driven movie metadata. Users will be able to register, set preferences, browse movie details, and discover new content through an intuitive interface similar to streaming platforms like Netflix. The system will integrate user authentication, LLM-based recommendations, and real-time movie data from external APIs to create a seamless and engaging experience.

## Key Features

This project builds a personalized movie recommendation web app that enhances user experience through secure authentication, intelligent recommendations, and an intuitive interface. Users can register, log in, and manage profiles, ensuring personalized interactions while protecting user data (User Authentication & Authorization). The system integrates GPT-4o and TMDB APIs to generate personalized movie suggestions and provide rich movie details in real-time (API Integration with External Services). Users can explore a customized homepage with recommendations, browse a Top 10 list per genre, and search for movies by title or category. Each movie detail page includes posters, descriptions, and related films, enhancing discovery. By implementing these key features, this project meets the course requirements by incorporating **two advanced features, authentication/authorization and API integration**, while delivering a seamless, Netflix-like user experience.

### User Registration & Profile  
- Users sign up with a username, age, and movie preferences.  
- During onboarding, they select 3 favorite movies and 3 preferred genres to personalize recommendations.  
- Users can view and manage their profile, including updating preferences and viewing liked/starred movies.  

### User Authentication & Authorization
- Users must register and log in to access personalized recommendations.  
- Authentication is handled securely using **NextAuth.js**, supporting email/password and third-party logins (Google, GitHub, etc.).  
- Authorization ensures data privacy, restricting access to personal movie lists and settings.

### Homepage & Recommendations
- Personalized movie recommendations generated through **GPT-4o API**, based on user preferences.  
- A Top 10 list for each genre with the highest ratings.  
- Search bar to find movies by title or genre that triggers **TMDB API call**.  
- Filtering the movies by user selecting a genre from a dropdown
- Sorting the movies by either recommendations rating, ascending alphabetical order, descending alphabetical order and year released (from the newest to the oldest)

### Movie Detail Page  
- Displays movie poster, title, genres, description, and release year.  
- Lists related/similar movies, powered by **GPT-4o API** and **TMDB metadata**.  

To stay within scope, the focus will be on core features, avoiding complex UI animations or excessive database operations. With a structured development plan and API-driven architecture, the project is feasible within four weeks while fulfilling the course requirements effectively.

## Technical Implementation

### Technical Stack & Architecture

- **Full-Stack Framework**: Next.js and Typescript
- **Styling & UI**: Tailwind CSS, shadcn/ui component libraries  
- **State Management**: Zustand or React Query  
- **API Handling**:  
  - API Routes for fetching and processing movie data  
  - Server Actions for handling user interactions and database mutations  
- **Database & ORM**:  
  - PostgreSQL for relational data storage  
  - Prisma as the ORM for database access and management  
- **Authentication & Security**:  
  - NextAuth.js for user authentication (OAuth, credentials, session handling)  
- **External Integrations**:  
  - [TMDB API](https://developer.themoviedb.org/docs/getting-started) for movie details, genres, ratings, and posters  
  - [GPT-4o API](https://platform.openai.com/docs/models/gpt-4o) for generating personalized movie recommendations   
- **Hosting & Deployment**:  
  - [Vercel](https://vercel.com/) for seamless deployment and scalability

### Database Schema & Relationships 
This database is designed to store user authentication, preferences, and interactions, ensuring a personalized movie recommendation experience while dynamically fetching movie details from the TMDB API. The **users table** supports both credential-based and OAuth logins, with fields for usernames, emails, hashed passwords, and OAuth provider details.  

To capture user preferences, the **user_preferences table** stores liked movies using TMDB movie IDs, while the **user_preferred_genres table** tracks user-selected favorite genres. The **search_history table** logs user searches to enhance recommendations, and the **sessions table** manages authentication tokens for logged-in users.

![image](https://github.com/user-attachments/assets/5335ea10-95f8-47b6-8e66-71f60f13c9d3)

The system requires a **PostgreSQL database** to store user data, movie preferences, and interactions. Key tables include:  
```sql
Table users {
  id integer [primary key]
  username varchar(255) [not null, unique]
  email varchar(255) [not null, unique]
  email_verified boolean [note:"Whether the user's email is verified"]
  age integer [note: 'Must be >= 0']
  password varchar(255) [not null, note:'Only for credential-based login (hashed password)']
  created_at timestamp
  updated_at timestamp
  provider_id string [note: "OAuth provider ID (e.g., Google)"]
  provider_name String [note: "e.g., 'google', 'github'"]
  access_token string [note:'OAuth token (caution)']
}

Table user_preferences {
  user_id integer
  liked_movie_id integer [note: 'TMDB movie id']
  liked_at timestamp
  createdAt datetime
  Primary Key (user_id, liked_movie_id)
}

Table sessions {
  id integer [primary key]
  user_id integer [not null, ref: > users.id]
  session_token varchar(512) [not null, unique]
  expires_at timestamp [not null]
}

Table user_preferred_genres {
  user_id integer
  genre_id integer [note: 'TMDB genre id']
  createdAt datetime
  Primary Key (user_id, genre_id)
}

Table search_history {
  user_id integer
  search_movie_id integer [note: 'TMDB movie id']
  searched_at timestamp
  id integer [primary key]
  Primary Key (id) [increment]
}

// Relationships (Foreign Keys)
Ref: user_preferences.user_id > users.id
Ref: search_history.user_id > users.id
```

**File Storage Requirements:**  
- **PostgreSQL** will store structured data (users, preferences, search_history).
- **Vercel Postgres** will support database hosting and management.
- **TMDB API** will provide movie posters and metadata instead of storing large media files locally.    

## Tentative Plan
With only two team members, the work will be **evenly distributed** to cover both frontend and backend development efficiently. Member A will focus on frontend and UI/UX tasks, while Member B focusing on backend end API integration tasks. They will also collaborate on integration tasks, deployment and testing.

### Week 1: Initial Setup & Core Infrastructure
- Member A:
  - Set up Next.js project with Typescript and configure Tailwind CSS and shadcn/ui
  - Design and implement basic UI components and routings (Homepage and Login/Registration page).  
  - Develope homepage UI, search bar for movie discovery and basic filter and sorting features.  
- Member B:  
  - Set up PostgreSQL database and define schema using Prisma.
  - Establish API connections with TMDB API (fetch movie data) and GPT-4o API (personalized recommendations).
  - Integrate the homepage search bar with TMDB API calls to fetch movie data.
  - Develope backend for movie data filtering and sorting

### Week 2: User Features & Core Functionality  
- Member A:  
  - Develop user profile page (allow updating preferences, managing liked/starred movies).
  - Design movie detail page UI to display posters, descriptions, genres, ratings and related movie suggestions. 
- Member B:  
  - Develop backend API routes to fetch and store user preferences in PostgreSQL.  
  - Process GPT-4o API responses to deliver personalized movie recommendations.
  - Implement server actions for user interactions (e.g., like/dislike movies).  

### Week 3: Refinement & Improvements  
- Member A:  
  - Finalize homepage UI, including a Top 10 list per genre ranked by movie ratings.  
  - Improve overall styling and add loading states & error handling for a better user experience.  
- Member B:  
  - Finalize movie data fetching and suggesting backend.
  - Implement NextAuth.js for user authentication (GitHub/Google login).
  - Deploy a development database (Vercel Postgres) for team testing.

### Week 4: Testing, Debugging & Deployment  
- Both Members:  
  - Conduct thorough frontend and backend testing, debugging any authentication, API, or UI issues.  
  - Deploy the project on Vercel. 
  - Finalize documentation and prepare for the final report.  
