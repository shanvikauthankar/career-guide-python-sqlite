# Career Guide – Python-Based Career Recommendation System

## Overview
Career Guide is a Python-based career recommendation system designed to help students explore suitable career options based on their academic background, interests and personal preferences.

The application collects information about students' class level, preferred academic stream and interests, then applies a scoring-based decision-making approach to suggest relevant career paths.

## Features
- **Student Input:** Collects class level and preferred academic stream.
- **Interest Assessment:** Evaluates interests in mathematics, technology, creativity, business, teamwork, research and problem-solving.
- **Scoring-Based Recommendations:** Assigns scores to different career categories based on student responses.
- **Career Suggestions:** Displays suitable career options based on the calculated scores.
- **Database Connectivity:** Uses MySQL to store student responses and generated career suggestions.
- **Two-Level Guidance:** Includes separate assessment functions for Class 10 and Class 12 students.

## Career Categories
The system evaluates six broad career categories:
- Engineering / Data Science
- Medical / Life Sciences
- Business / Finance
- Arts / Media / Literature
- Law / Social Sciences
- Research / Academia

## Technologies Used
- Python
- MySQL
- MySQL Connector for Python
- SQL

## How It Works
1. The student selects their class level.
2. The student provides their preferred academic stream.
3. The application asks questions about interests and preferences.
4. Python processes the answers using conditional statements and a scoring mechanism.
5. The system calculates scores for different career categories.
6. A suitable career suggestion is displayed.
7. Student responses and the recommendation are stored in the MySQL database.

## Database
The project uses a MySQL database named `career` with a `users` table to store student information, interest responses and career suggestions.

## Future Enhancements
- Expand the career database with more professions.
- Include detailed information about courses and qualifications.
- Improve recommendation accuracy.
- Add a graphical user interface.
- Provide additional career guidance resources.

## Author
**Shanvi Shrihari Kauthankar**

---

*Developed as a Python and SQL project to help students make more informed career choices.*
