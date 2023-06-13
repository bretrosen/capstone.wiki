# MVP Feature List
DebateMyProfessors is a website for students to review professors, see other reviews, and simulate debates between professors which will be resolved via a DnD-style combat with each professor's attributes based on the aggregate data of their reviews.

## 1. New account creation, login, logout, & demo user login
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* All users are directed to the home page, which shows the search bar for professors.
* Logged out users can only view reviews.

## 2. Hosting on Render

## 3. Reviews
* Logged in users can post reviews of a professor.
* Logged in users can edit and delete their own reviews.
* All users can view reviews.

## 4. Professors
* Logged in users can add new professors to the site.
* Logged in users can edit the details for a professor they added and delete the professor from the site.
* All users can view details for a professor.
* The professor details page shows aggregate data for all reviews of a professor, and the last 20 reviews of a professor.

# Future Features

## 5. Courses
* Logged in users can add new courses to the site.
* All users can view courses.

## 6. Debates
* Logged in users can create a debate between two professors.
* The debate page shows the winner of the debate. Debate results don't persist in the database, but the details of the debate do, and it can be simulated repeatedly.

# Bonus Features

## 7. AWS Implementation
* When adding a professor or a debate, logged in users can upload image files of approved file extensions.

## 8. Search
* All users can search for a professor and view their reviews.

## 9. Likes
* Logged in users can like a review.
