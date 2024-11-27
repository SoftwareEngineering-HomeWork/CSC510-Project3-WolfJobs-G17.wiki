WolfJobs API

User Authentication and Profile Management
1. createSession: User Sign-In
Description: Authenticates a user based on email and password, then generates a JSON Web Token (JWT) for session management.
Process:
Checks if a user with the provided email exists in the database.
Validates the password against the stored credentials.
Returns a JWT token if authentication is successful.
Error Handling: Returns status code 422 for invalid credentials and 500 for server errors.
\




2. signUp: User Registration
Description: Registers a new user and provides a JWT token upon successful registration.
Process:
Checks if the email is already registered.
Validates if the password and confirmation password match.
Creates a new user in the database.
Returns a JWT token and user information.
Error Handling: Returns status code 422 for mismatched passwords, 500 for internal errors.


3. getProfile: Fetch User Profile
Description: Retrieves user information based on the user ID.
Process:
Queries the database for the user with the specified ID.
Returns the user's profile data.
Error Handling: Returns 500 for internal errors.


4. editProfile: Update User Profile
Description: Updates a user's profile information, including name, password, skills, and more.
Process:
Fetches the user by ID and updates the specified fields.
Saves the changes to the database.
Error Handling: Returns 500 for server errors.
History Management


5. createHistory: Create User History
Description: Creates a calorie history entry for a user.
Process:
Accepts details like date, calories gained, and calories burned.
Links the history to a user by ID.
Error Handling: Returns 500 for server errors.


6. getHistory: Fetch User History
Description: Retrieves a user's history for a specific date.
Process:
Searches the history database by user ID and date.
Returns the matching history record.
Error Handling: Returns 500 for server errors.
Job Management


7. createJob: Create a Job Posting
Description: Allows a user to create a job posting with specified details like location, pay, and required skills.
Process:
Fetches the user creating the job.
Creates a new job entry linked to the manager's ID and details.
Error Handling: Returns 500 if job creation fails.


8. index: List All Jobs
Description: Retrieves all job postings in descending order of creation date.
Process:
Queries the database for all job entries.
Returns a list of jobs.
Error Handling: None specified.


9. closeJob: Close a Job Posting
Description: Marks a job posting as closed.
Process:
Updates the status of a specified job to "closed."
Error Handling: Returns 500 for server errors.
Application Management


10. createApplication: Submit a Job Application
Description: Allows a user to apply for a job by providing personal details and application-specific information.
Process:
Checks if the user has already applied for the job.
Creates a new application record if no duplicate exists.
Error Handling: Returns 400 if the user has already applied, 500 for server errors.


11. fetchApplication: List All Applications
Description: Retrieves all submitted job applications, sorted by creation date.
Process:
Queries the database for all applications.
Returns a list of applications.
Error Handling: None specified.


12. fetchspecificApplication: Get Specific Application
Description: Fetches a specific application by applicant ID.
Process:
Queries the database for an application linked to the provided applicant ID.
Returns the application details or an error message if not found.
Error Handling: Returns 400 for missing applications, 500 for server errors.


13. modifyApplication: Update Application Status
Description: Updates the status of an application and optionally records answers or ratings.
Process:
Fetches the application by its ID.
Updates the status to "grading" or "rating" and stores the respective answers or ratings.
Saves the updated application.
Error Handling: Returns 500 for server errors.


14. acceptApplication: Approve an Application
Description: Marks an application as accepted.
Process:
Updates the status of the specified application to "accepted."
Error Handling: Returns 500 for server errors.


15. rejectApplication: Reject an Application
Description: Marks an application as rejected.
Process:
Updates the status of the specified application to "rejected."
Error Handling: Returns 500 for server errors.
Search and Email Functionality


16. searchUser: Search for Jobs
Description: Searches for job postings based on a name or keyword.
Process:
Performs a case-insensitive search for jobs using a regular expression.
Returns matching job records.
Error Handling: Returns 500 for server errors.


17. generateOtp: Generate and Send OTP
Description: Generates a one-time password (OTP) and emails it to the user.
Process:
Creates an OTP record in the database linked to the user ID.
Fetches the user's email and sends the OTP using a Gmail SMTP server.
Error Handling: Returns 500 for server errors or email issues.


18. verifyOtp: Verify OTP
Description: Validates a user's OTP and marks the user as verified if correct.
Process:
Checks the OTP against the database record.
Removes the OTP entry and updates the user’s verification status.
Error Handling: Returns 422 for invalid OTP, 500 for server errors.
General Information
Database Models Used:

User: Handles user data and authentication.
History: Manages user calorie history.
Job: Stores job posting details.
Application: Tracks job applications.
AuthOtp: Stores one-time passwords for user verification.
Environment Variables:

EMAIL: Email address used for sending OTPs.
PASS: Password for the email account.
Security Notes:

Passwords are validated in plain text; should be encrypted using hashing (e.g., bcrypt).
JWT tokens should use environment secrets for security.
This document serves as a comprehensive guide for understanding and maintaining the API.






