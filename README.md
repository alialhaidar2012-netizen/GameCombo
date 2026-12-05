GameCombo

GameCombo is a web-based game collection featuring classic titles such as Pong, Snake, and Tic-Tac-Toe. The application includes a fully functional user authentication system, allowing players to create accounts, log in, and compete for a spot on the global leaderboard.

Features

The platform offers a variety of classic games, each with its own unique mechanics and controls. Players can access these games through a central hub after logging in. The application tracks the outcome of each match, awarding or deducting trophies based on whether the player wins or loses. This creates a competitive environment where players can monitor their progress over time.

A key feature of GameCombo is the global leaderboard, which displays the top 100 players based on their trophy count. This allows users to see how they stack up against others and provides a long-term goal to strive for.

User authentication is handled through Firebase, supporting both email/password registration and Google Sign-In. This ensures a secure and streamlined login experience. All player data, including trophies and game history, is stored securely in Firestore, allowing users to access their profile and progress from any device.

Technical Challenges and Solutions

Integrating Google Sign-In with Firebase presented a significant technical challenge. It required configuring the Google Cloud Console, setting up OAuth consent screens, and ensuring the correct scopes were requested during the authentication flow. Handling the asynchronous nature of the authentication process and gracefully managing potential errors, such as a user canceling the sign-in popup, were critical to creating a smooth user experience.

Another major challenge was the secure and efficient storage of game results. Each match outcome needed to update the player's trophy count in real-time while also maintaining a history of their performance. This required careful structuring of the Firestore database to ensure that updates were atomic and that the leaderboard could be queried efficiently without overloading the database.

Development Notes and Credits

This project was developed with the assistance of AI tools. While the core game logic, the authentication flow, and the database architecture were designed and implemented by the project author, the AI provided extensive support in two main areas. First, it helped in debugging the complex Firebase authentication process, particularly the Google Sign-In integration. Second, the AI was used to generate the visual styling and CSS for the application, helping to create a polished and engaging user interface.

The idea of creating a multi-game platform with a competitive leaderboard system, as well as the overall implementation of the game mechanics and database structure, were executed by the project author. This project demonstrates a strong ability to integrate third-party services, manage user data securely, and build an engaging, interactive web application.
