# Interfaces

Authors: Dylan Montgomery, Ethan Novak

***

There are a total of 10 distinct interfaces.

- [User Interface (UI/UX)](https://github.com/Robert1430/Wisetraveler-wiki/wiki/User-Interface-(UI-UX))
: This is the presentation layer of the web application, including key components such as the navbar, footer, landing page, etc.

- [AI Assistant Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/AI-Assistant-Interface)
: This is the interface where users interact with the AI chatbot to get travel-related recommendations and information.

- [Interactive Map Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Interactive-Map-Interface)
: This is the interface where users can interact with the Google Maps API.

- [Health and Safety Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Health-&-Safety-Interface)
: This is the interface that provides real-time health and safety alerts specific to the country the user is visiting. 

- [Quiz Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Quiz-Interface)
: This interface allows users to take a quiz to help determine which country they should visit.

- [Account Management Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Account-Management-Interface)
: This includes features that allows users to update account settings.

- [Login Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Login-Interface)
: This allows users to log into their accounts.

- [Sign-Up Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Signup-Interface)
: This allows users to sign up for accounts. 

- [Calendar Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Calendar-Interface)
: This interface provides users with a calendar feature to plan and manage their trips.

- [Forgot Password Interface](https://github.com/Robert1430/Wisetraveler-wiki/wiki/Forgot-Password-Interface)
: This interface allows users to reset their passwords.

***

# User Interface (UI/UX)
Authors: Ethan Novak

The presentation layer of WiseTraveler is built using Next.js framework and features a responsive design that works across diverse devices including smartphones, tablets, laptops, and desktops. This interface serves as the primary point of interaction for users, encompassing all visual elements and interactive components, including the navbar, landing page, and footer. The UI/UX is designed to be user-centric, focusing on accessibility and intuitive navigation to help travelers prepare for their journeys effectively. As the outermost layer of the application, it connects users to all other functional interfaces within the system.

***

# AI Assistant Interface
Authors: Ethan Novak

The AI Assistant Interface is a chatbot that users can directly interact with for travel-related questions and planning. This feature utilizes the OpenAI API implemented through Node.js and provides tailored recommendations based on information from each user's profile. The chatbot is designed to assist with research and trip planning, offering personalized guidance that helps travelers prepare for their journeys. This interface represents one of WiseTraveler's core capabilities, allowing for conversational interaction that makes complex travel planning more accessible and personalized.

***

# Interactive Map Interface
Authors: Ethan Novak

The Interactive Map interface integrates the Google Maps API through Node.js, enabling users to discover and explore potential destinations. This feature aids in discovery of countries users are planning to visit, allowing them to better understand their destinations. The map serves as both a planning tool and a discovery feature, helping travelers explore points of interest. 

***

# Health and Safety Alerts Interface
Authors: Ethan Novak

The Health and Safety Alerts feature provides real-time safety information specific to users' selected destinations. This partially functional prototype interface features information about potential health risks and safety concerns in different regions, helping travelers stay informed about changing conditions. The interface aims to enhance traveler safety by consolidating relevant alerts about dangerous animal sightings, criminal activity, and health risks in one accessible location, though some functionality will be expanded in the final product.

***

# Quiz Interface
Authors: Ethan Novak

The Quiz interface helps users determine which country best suits their travel preferences through an interactive questionnaire. This fully functional feature in the prototype assists travelers who are uncertain about their destination by narrowing down options based on their responses. The personalized recommendation system analyzes user preferences to suggest appropriate travel destinations, helping to match travelers with locations that align with their interests and travel style.

***

# Account Management Interface
Authors: Ethan Novak

The Account Management features allow users to manage personal information, such as updating their username, password, date of birth, and legal name. 

***

# Login Interface
Authors: Ethan Novak

The Login Interface provides a secure entry point for returning users to access their WiseTraveler accounts. This fully functional feature in the prototype authenticates users by validating their credentials against the PostgreSQL database managed through Supabase. The interface includes standard fields for username/email and password input, along with security measures to protect user data. 

***

# Sign-Up Interface
Authors: Ethan Novak

The Sign Up Interface allows new users to create WiseTraveler accounts with personalized profiles. This fully functional prototype feature collects essential user information needed to create tailored travel recommendations and experiences. The interface guides users through registration steps, collecting relevant travel preferences and security credentials while ensuring compliance with data privacy regulations. The sign-up process connects directly to the PostgreSQL database through Supabase.

***

# Calendar Interface
Authors: Ethan Novak

The Calendar feature helps travelers organize and visualize their trip timelines. This interface assists users in planning itineraries, tracking important dates, and managing their travel schedule. The calendar helps to provide a comprehensive view of the user's travel timeline, helping them coordinate activities, accommodations, and transportation throughout their journey.

***

# Forgot Password Interface
Authors: Ethan Novak

The Forgot Password Page provides an account recovery mechanism for users who are unable to access their accounts due to forgotten credentials. This interface implements a secure password reset workflow that verifies user identity through email verification before allowing credential updates.
