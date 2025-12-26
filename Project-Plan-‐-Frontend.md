# 1. Pages & Layout
## 1.1 Global Layout

**Header:**
- Site Logo
- Search Bar
- User Profile Button
- Four additional buttons:
    - Advanced Search
    - Films
    - Watchlist
    - Reviews

**Footer:**
- Larger site map
- Copyright information
- Description of our website
- License / Legal Information

## 1.2 Home Page
Route: "/"
Description: This is the default landing page whenever you go to www.cinecritic.com

- Search bar (/)
- Advanced Search (/advanced)
- Random Recommendations (fetch movies from /recommendations, clicking image will take you to /movie/:movie_id)

## 1.3 Movie Page
Route: "/movie/:movie_id"
Description: Show details about the movie, and all the reviews.

- Contains movie poster/image
- Title of the movie
- Release date:
- Genres
- Film Crew including actors
- Movie Description
- Reviews from users (shows top 5, by default sort by popularity descending). Click to expand

## 1.4 Search Results Page
Route: "/movie/:name=search_query"
Description: Show any movies that contain the search query in their name.

- Show movie cards
    - Title of the movie
    - Release year
    - Description that does not break out of the box, transparent blend towards the bottom of the card
- Show how many matching search results
- Show 10 to 20 cards per page

## 1.5 Advanced Search Page
Route: "/advanced"
Description: Contains a large form containing multiple search filters to create a complex query to the db

- Form
    - Movie Title (string)
    - Genre (enums)
    - Release Year (string)
    - Crew (string)
    - Rating (number)
- Submit button
    - On submit, for every filled in search term: ("/movie/name={title}&genre={genre}&release={releaseYear}&crew={crew}&rating={rating}") remove each key pair that is not filled in.

## 1.6 User Profile Page
Route: "/users/:user_id"
Description: Display user information. If you are the matching user and logged in, display edit controls for your user profile.

## 1.7 User Watchlist Page
Route: "/watchlist/:user_id"
Description: Display a user's watchlist. If you are the matching user and logged in you can display and edit the watchlist.

# 2. Frontend Architecture
## 2.1 Routes and layout
Host front end web server on Render.
Use Node.js, React to develop the front-end web application.
Compatible with Mobile and PC devices

## 2.2 Data Models (Frontend View)
User
Movies
Crew
Watchlist

## 2.3 Permissions and Rules
- User
- Admin

## 2.4 API Contract (Request and Response body format)
Auth Routes
User Routes
Movie Routes
Watchlist Routes

## 2.5 Code Style Guide

This project follows the Google JavaScript Style Guide: https://google.github.io/styleguide/jsguide.html

Style is enforced with ESLint (eslint-config-google) and formatting is handled by Prettier. ESLint is configured to defer formatting rules to Prettier to avoid conflicts.

For our API documentation we will use Swagger: https://swagger.io/docs/

### 2.5.1 Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## 2.6 Unit Testing
Testing is done using Vitetest. It is also compatible with some of Jest APIs.
[Vitest](https://www.npmjs.com/package/vitest)
npm install vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event --save-dev