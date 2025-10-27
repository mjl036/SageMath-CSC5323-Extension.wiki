# Overview
The Matrix Teaching Interface is designed to help users practice and learn key linear algebra concepts interactively. It combines matrix input functionality with teaching questions and provides progressive hints and video-based assistance.

# Screen Layout
The interface consists of two main sections:

# 1. Matrix Input
Rows and Columns:
Two QSpinBox controls allow users to set the number of rows and columns for the matrix.
Matrix Table:
A QTableWidget displays the matrix grid where users can input numeric values.

# 2. Teaching Questions
• Questions:
  • What is the determinant?
  • What are the eigenvalues?
  • Is the matrix invertible?

• Each question includes:
• A QLabel for the question text.
• A QLineEdit for user input.
• A Help button that opens an instructional video in a pop-up window.

# Bottom Buttons
• Check Answer: Validates user responses and provides feedback.
• Clear: Resets all inputs and the matrix table.
• Exit: Closes the application.

# Functionality
#• Dynamic Matrix Size:
   Changing row/column spin boxes updates the matrix table size.
#• Answer Validation:
     Determinant and eigenvalues are computed using NumPy.
     Invertibility is checked based on determinant value.

#• Progressive Hints:
   • First incorrect attempt → Basic hint.
   • Second incorrect attempt → Detailed hint.
   • Third incorrect attempt → Video pop-up.

#• Instructional Videos:
  • Each Help button links to a YouTube tutorial for the respective concept.


