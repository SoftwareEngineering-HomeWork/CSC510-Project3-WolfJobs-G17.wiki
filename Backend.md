Introduction
Welcome to the WolfJobs API documentation. This wiki provides comprehensive information about the backend API that powers the WolfJobs platform.
Table of Contents
System Overview
Core Components
Authentication
4. Job Management
Application System
Technical Details
System Overview
WolfJobs API is built on Node.js and provides the backend infrastructure for a job portal platform. The system manages user authentication, job postings, applications, and user profiles.
Key Features
User authentication and authorization
Job posting and management
Application processing
Email verification
Profile management
Core Components
User Management
Profile Creation: Users can create and maintain detailed profiles
Role Management: Supports different user roles (job seekers, managers)
Profile Updates: Allows users to modify their information including:
Personal details
Skills
Availability
Contact information
Data Models
User Model
Job Model
Application Model
AuthOTP Model
History Model
Authentication
Registration Process
User submits registration details
System validates input
OTP sent to email
Email verification completed
Profile activated
Security Features
JWT-based authentication
Password validation
Email verification
Session management
Token expiration
Job Management
Job Posting Features
Detailed job descriptions
Custom screening questions
Skills requirements
Location specifications
Salary information
Job Status Management
Open positions
Closed positions
Application tracking
Search functionality
Application System
Application Process
Initial Submission
Basic information
Skills matching
Contact details
Processing Stages
Screening
Grading
Rating
Final decision
Application Rules
No duplicate applications
Status tracking
Multi-stage evaluation
Automated notifications
Technical Details
Technology Stack
Backend: Node.js
Database: MongoDB
Email Service: Nodemailer
Authentication: JWT
Architecture: RESTful API
Implementation Standards
Modular controller structure
Consistent error handling
CORS support
Secure data transmission
Error Management
Input validation
Authentication errors
Server errors
Duplicate prevention
API Response Format
}
Best Practices
✅ Consistent error handling
✅ Secure authentication
✅ Input validation
✅ CORS handling
✅ Modular structure
✅ Clear documentation
✅ Proper status codes