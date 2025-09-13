README.md (Written in Your Style)

# AI-Driven Tic-Tac-Toe with Hand Tracking

This is a web-based Tic-Tac-Toe game where you can play against an AI opponent that actually thinks using Monte Carlo Tree Search (MCTS). But what makes it even cooler? You can play with hand gestures instead of just clicking with a mouse.

Features

AI Opponent – Uses MCTS with RAVE integration for smarter decision-making.
Gesture-Based Controls – Play the game by pointing at the board (uses MediaPipe Hands for tracking).
Mouse Input Support – If you don’t feel like using gestures, just play with clicks.
Difficulty Levels – AI gets stronger at higher difficulties (Easy, Medium, Hard).Real-Time AI Processing – AI thinks fast without slowing down gameplay.
Smooth UI Transitions – Works seamlessly whether you use a mouse or camera mode.

How to Play
Option 1: Using a Mouse
	1.	Open index.html in a browser.
	2.	Click on any available cell to make your move.
	3.	AI will respond with its move.
	4.	First to three in a row wins!

Option 2: Using Hand Gestures
	1.	Click the “Camera Mode” button to switch to hand-tracking mode.
	2.	Make sure your hand is visible to the webcam.
	3.	Point at a cell and hold your finger still for 3 seconds to select it.
	4.	The AI plays its move, and the game continues.

How It Works
	•	The AI simulates thousands of random games before deciding on the best move.
	•	It uses Rapid Action Value Estimation (RAVE) to speed up learning in early moves.
	•	Hand tracking is powered by Google’s MediaPipe Hands, which detects finger movements.
	•	A dwell-time mechanism ensures moves aren’t triggered accidentally when using gestures.

Developed By

 Alex Thomas Doherty
 21430266