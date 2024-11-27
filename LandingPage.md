# LandingPage Component

The `LandingPage` component is a functional React component that serves as the landing page for the application. It provides users with options to sign up or log in, along with a brief description of the platform's offerings.

## File Path
`frontend/src/Pages/Auth/landingPage.tsx`


## Component Structure

### Overview
The `LandingPage` component utilizes the `useNavigate` hook from `react-router-dom` to handle navigation between different routes in the application.

### JSX Structure
The component returns a structured layout that includes:

- A title section that highlights the challenges faced by students.
- A description section that invites users to join the team.
- Two buttons for user actions: **Sign Up** and **Login**.
- Two images that enhance the visual appeal of the landing page.

### Styles
Inline styles are used throughout the component to define the layout and appearance of elements. Key styles include:

- **Positioning**: Absolute positioning is used to place elements precisely on the page.
- **Typography**: Different font families, weights, and sizes are applied to enhance readability and aesthetics.
- **Colors**: A color scheme is implemented to differentiate between buttons and text.

## Navigation
- **Sign Up Button**: Navigates to the registration page (`/register`) when clicked.
- **Login Button**: Navigates to the login page (`/login`) when clicked.

## Example Usage
To use the `LandingPage` component, simply import it into your desired parent component and include it in the JSX:


## Props
The `LandingPage` component does not accept any props.

## Notes
- Ensure that the images referenced in the component are available in the specified paths.
- The component is designed to be responsive; however, additional media queries may be necessary for optimal display on smaller screens.

## License
This component is part of the CSC510 Project and is subject to the project's licensing terms.