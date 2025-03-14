# 🎬 Movie Recommender System - Project Proposal

## Motivation

With the overwhelming number of movies available on streaming platforms, users often struggle to find content that matches their preferences. Traditional recommendation systems rely on collaborative filtering or content-based filtering, which requires extensive user interaction data to generate meaningful suggestions. This leads to challenges such as the cold-start problem for new users and sparse data. As a result, many users are left with generic or inaccurate suggestions, leading to decision fatigue and a less enjoyable viewing experience.

This project aims to build a **web-based movie recommendation system** that enhances personalized content discovery by integrating a Large Language Model (LLM) via API calls. Unlike traditional models, LLMs can infer user preferences from minimal input, making them particularly effective for new users. By leveraging well-crafted prompts, the system can provide movie suggestions based on natural language descriptions, creating a more dynamic and interactive recommendation experience.  

The target users are movie lovers seeking personalized recommendations without needing an extensive watch history. Whether they are casual viewers looking for quick suggestions or users exploring niche genres, our platform will offer an intuitive way to register, set preferences, browse movie details, and discover content, just like Netflix. By combining LLM-driven intelligence with a seamless user interface, this project aims to make movie discovery smarter and more engaging.

## Objective
The goal of this project is to develop a web-based movie recommendation system that enhances personalized content discovery by integrating a Large Language Model (LLM) for intelligent movie suggestions. The system will allow users to register, set preferences, explore movie details, and receive personalized recommendations through an intuitive and modern interface, similar to streaming platforms like Netflix.

## Key Features

This project builds a personalized movie recommendation web app that enhances user experience through secure authentication, intelligent recommendations, and an intuitive interface. Users can register, log in, and manage profiles, ensuring personalized interactions while protecting user data (User Authentication & Authorization). The system integrates GPT-4o and TMDB APIs to generate personalized movie suggestions and provide rich movie details in real-time (API Integration with External Services). Users can explore a customized homepage with recommendations, browse a Top 10 list per genre, and search for movies by title or category. Each movie detail page includes posters, descriptions, and related films, enhancing discovery. By implementing these key features, this project meets the course requirements by incorporating **two advanced features, authentication/authorization and API integration**, while delivering a seamless, Netflix-like user experience.

### **User Registration & Profile**  
- Users sign up with a **username, age, and movie preferences**.  
- During onboarding, they **select 3 favorite movies and 3 preferred genres** to personalize recommendations.  
- Users can **view and manage their profile**, including updating preferences and viewing liked/starred movies.  

### **User Authentication & Authorization**  
- Users must **register and log in** to access personalized recommendations.  
- Authentication is handled securely using **NextAuth.js or Firebase Auth**, supporting email/password and third-party logins (Google, GitHub, etc.).  
- **Authorization ensures data privacy**, restricting access to personal movie lists and settings.

### **Homepage & Recommendations**  
- **Personalized movie recommendations** generated through **GPT-4o API**, based on user preferences.  
- A dynamically ranked **Top 10 list for each genre** based on reviews.  
- **Search bar** to find movies by title or genre.  

### **Movie Detail Page**  
- Displays **movie poster, title, genres, description, and release year**.  
- Lists **related/similar movies**, powered by **GPT-4o API** and **TMDB metadata**.  

To stay within scope, the focus will be on core features, avoiding complex UI animations or excessive database operations. With a structured development plan and API-driven architecture, the project is feasible within one month while fulfilling the course requirements effectively.

## Technical Implementation 

### Technical Stack & Architecture
- **Next.js (Full-Stack)**
- **Frontend**: Tailwind CSS for styling, shadcn/ui component libraries  
- **Backend**: Next.js 13+ with App Router  
- **State Management**: Server Components for backend logic  
- **API Handling**:  
  - API Routes for fetching and processing movie data  
  - Server Actions for handling user interactions and database mutations  
- **External Integrations**:  
  - **TMDB API**: Fetches movie details, genres, ratings, and posters dynamically
  - **GPT-4o API**: Generate personalized movie recommendations based on user input and previous selections

### Database Schema & Relationships
The system requires a **PostgreSQL database** to store user data, movie preferences, and interactions. Key tables include:  

- **Users Table**  
  - `id` (Primary Key)  
  - `username`  
  - `age`  
  - `email`  
  - `password` (hashed)  
  - `created_at`  

- **Movies Table**  
  - `id` (Primary Key)  
  - `title`  
  - `genre`  
  - `poster_url`  
  - `description`  
  - `release_year`  
  - `rating`  

- **User Preferences & Interactions**  
  - `user_id` (Foreign Key → Users)  
  - `movie_id` (Foreign Key → Movies)  
  - `liked_movies` (List of liked/starred movies)  
  - `preferred_genres` (Genres selected during onboarding)  

**File Storage Requirements:**  
- **PostgreSQL** will store structured data (users, movies, preferences).  
- **TMDB API** will provide movie posters and metadata instead of storing large media files locally.    

## Tentative Plan

With only two team members, the work will be **evenly distributed** to cover both frontend and backend development efficiently. Each member will take on specific responsibilities while collaborating on integration tasks.

### **Week 1: Initial Setup & Backend Development**  
- **Member A (Frontend & UI/UX)**:  
  - Set up **Next.js project**, configure **Tailwind CSS**, and design basic UI components (homepage, login, movie detail page).  
- **Member B (Backend & API Integration)**:  
  - Implement **user authentication** using **NextAuth.js or Firebase Auth** for secure login and registration.  
  - Set up **PostgreSQL database** and establish API connections with **TMDB API** and **GPT-4o API**.  

### **Week 2: User Features & Core Functionality**  
- **Member A**:  
  - Build **user profile page**, allowing users to update preferences and manage liked/starred movies.  
  - Design and integrate **movie detail page UI** to display posters, descriptions, and related movies.  
- **Member B**:  
  - Develop **backend API routes** to fetch and store user preferences.  
  - Process **GPT-4o API responses** to deliver personalized movie recommendations.  

### **Week 3: Refinement & Enhancements**  
- **Member A**:  
  - Finalize **homepage UI**, including a **Top 10 list per genre** and **search bar** for movie discovery.  
  - Improve overall styling and responsiveness.  
- **Member B**:  
  - Optimize **API calls and database queries** for efficiency.  
  - Implement **authorization checks** to restrict access to user-specific data.  

### **Week 4: Testing, Debugging & Deployment**  
- **Both Members**:  
  - Conduct **frontend and backend testing**, debugging any authentication, API, or UI issues.  
  - Ensure smooth integration between **frontend UI and backend logic**.  
  - Deploy the project on **Vercel or Firebase**, finalize documentation, and prepare for submission.  

By following this structured plan, we ensure that the key features are implemented efficiently within the timeframe, meeting both functional and course requirements.
