# Processes

Authors: Amonte Edwards, Justin Corley

***

This page outlines the core workflows users engage with when using WiseTraveler. Each process highlights the step-by-step journey a user takes to achieve specific goals within the app—breaking each process down by purpose, prerequisites, steps, system behavior, and expected outcomes for clarity.

***
## Logging In/Signing Up
Authors: Justin Corley

### Purpose
Enable users to securely access their accounts.

### Prerequisites
- User is on login or signup page.

- Supabase Authentication and Database are functional.

- Internet connection is active.

### Steps
1. User enters email and password.

2. Request is sent to Supabase Auth.

3. Supabase verifies credentials.

4. User is redirected to dashboard/profile.

### System Behavior
- Cookie session is stored.

- Failed attempts return visible error banner.

### Expected Outcome
- Authenticated user enters app.

- Unauthenticated user sees login error.

***

***
## Recovering a Password
Authors: Justin Corley

### Purpose
Allow users to securely reset their passwords.

### Prerequisites
- User has an account.

- User is on forgot password page.

- Supabase Auth and Brevo SMTP are working.

- Internet connection is active.

### Steps
1. User enters email.

2. Reset link is sent via Supabase.

3. User clicks link and is redirected to reset password page.

4. User sets new password.

### System Behavior
- Uses resetPasswordForEmail() from Supabase.

- Logs recovery attempt.

### Expected Outcome
- User receives reset email.

- User can safely change password.

***

## Getting Travel Recommendations
Authors: Amonte Edwards

### Purpose
Provides users with personalized travel suggestions using AI and display them on an interactive map.

### Prerequisites
- User has opened the WiseTraveler web app.

- OpenAI API and Google Places API are functional and connected.

- Internet connection is active.

### Steps
1. User is greeted by the AI chat interface on page load.

2. User types a travel-related question (e.g., *"What are the best offbeat places to visit in Italy?"*).

3. Query is sent to the OpenAI API, guided by a system prompt that restricts responses to travel-related content.

4. AI returns a travel insight and a list of destination names.

5. Backend extracts destinations and queries Google Places API for coordinates.

6. Coordinates are returned to the frontend.

7. Google Maps component updates, placing markers at the suggested locations.

### System Behavior
- Chat system verifies query is travel-related.

- Uses static fallback locations in development or offline scenarios.

- API responses are logged for debugging purposes.

### Expected Outcome
- User sees meaningful, tailored travel suggestions.

- Map pins reflect the suggestions visually for easy exploration.

***

## Exploring Locations on the Map
Authors: Amonte Edwards

### Purpose
Allow users to visually explore destination suggestions on a map.

### Prerequisites
- User has received AI-generated suggestions.

- Google Maps API key is loaded and valid.

- Frontend has permission to render the map.

### Steps
1. After AI returns destination names, coordinates are resolved via Google Places API.

2. Frontend receives coordinate data.

3. Google Maps dynamically renders POIs with clickable markers.

### System Behavior
- Map component rerenders based on coordinates passed from the chat response.

- Marker tooltips or info windows may be displayed in future versions.

### Expected Outcome
- User sees visual markers for all suggested locations.

- Map allows quick scanning of geographic regions for trip planning.

***

## Getting Health & Safety Advisories
Authors: Amonte Edwards

### Purpose
Inform users about health, safety, and legal precautions relevant to their destination.

### Prerequisites
- User asks a safety-related question (e.g., *"Are there any travel advisories for Thailand?"*).

- Backend has access to up-to-date advisory data (live or mock).

### Steps
1. User enters a location query into the chat interface.

2. System routes the query to the OpenAI API.

3. AI presents advisories in a concise, user-friendly chat response in a risk/tip format.

### System Behavior
- Chatbot identifies health/safety context via a structured prompt.

- System gracefully handles unavailable data with fallback messages.

### Expected Outcome
- User receives clear, travel-specific safety advice (laws, vaccines, etc.).

- User can make informed decisions before or during a trip.

***

## Filtering & Personalized Results
Authors: Amonte Edwards

### Purpose
Enable users to customize recommendations based on preferences like budget, travel style, or trip type.

### Prerequisites
- Filter UI is developed and exposed on frontend.

- Backend logic accounts for filter criteria when prompting the AI.

### Steps
1. User selects filters (e.g., *"Travelling with kids"*, *"Eco-friendly destinations"*, or *"Business trip"*).

2. Filters are sent alongside the user query to the backend.

3. OpenAI prompt dynamically includes user preferences.

4. Recommendations returned are contextually relevant to the selected filters.

5. Map and chat update accordingly.

### System Behavior
- Filters modify how AI is prompted.

- Responses remain travel-focused but tailored to the user's profile.

### Expected Outcome
- User receives suggestions that align better with their unique needs or travel styles.
