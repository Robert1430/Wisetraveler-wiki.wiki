# Process
Authors: Amonte Edwards

***

This page outlines the core workflows users engage with when using WiseTraveler. Each process highlights the step-by-step journey a user takes to achieve specific goals within the app.

***

# Getting Travel Recommendations
Authors: Amonte Edwards

Users open the WiseTraveler web app and the AI chat interface will greet the user with a travel-specific prompt. The user will enter a question (e.g., *"What are the best offbeat places to visit in Italy?"*). The system routes the query to OpenAI's API with a location-specific function call. The response includes: a curated travel recommendation and a list of coordinates for display. The frontend map updates dynamically—pinning suggested locations using Google Maps.

***

# Exploring Locations on the Map
Authors: Amonte Edwards

The goal is for users to visually explore travel destinations provided by AI. The user receives recommendations from the AI and each recommended location is matched with real-world coordinates. Google Maps component updates with new POIs (points of interest) where users will be able to click markers to view more information.

***

# Getting Health & Safety Advisories
Authors: Amonte Edwards

Users will be able to stay informed about local laws, health precautions, and safety alerts when they ask a safety-related question (e.g., *"Are there any travel advisories for Thailand?"*). The AI recognizes the request and routes it to the appropriate health and safety endpoint. The backend fetches relevant safety data and returns a structured response formatted for readability via the chat interface.

***

# Filtering & Personalized Results
Authors: Amonte Edwards

Filters like "budget traveler" or "traveling with kids" will be available to registered users. These recommendations are refined using custom prompts or tags. The chat and map results dynamically adjust to reflect user preferences.
