This application is a simple PyQt5 GUI tool for students and anyone needing to perform basic algebraic computations. It focuses on quadratic equations and linear slopes between two points.

# 1. Input
The user provides input in three main sections of the interface:
* Quadratic Coefficients: Enter values for 'a', 'b', and 'c' which correspond to a quadratic equation. These are typed into three separate input fields.
* Point for Slope (Quadratic): Enter a value for 'x₀' to compute the slope of the quadratic equation at that point.
* Two Points (Linear Slope): Enter values for two points: (x₁, y₁) and (x₂, y₂). Each value has its own input field.
* Validation is performed so that missing or invalid numbers (non-numeric input, missing required field, or impossible operations like dividing by zero) trigger error messages.

# 2. Button Functions
Three buttons control the main functionality:
* Compute Roots: This button finds the roots of the quadratic equation. It detects if the roots are real or complex and displays the answer in the result section.
* Compute Slope of Quadratic: This button calculates the slope (derivative) of the quadratic function for the input value 'x₀'. Result is shown in the slope output field.
* Compute Slope: This button computes the slope between two given points. It checks that x₁ and x₂ are not equal (since the slope would be undefined), then shows the result in the output label.

# 3. Functionality
* Results are immediately displayed after pressing each button, formatted with up to four decimal places for clarity.
* If inputs are invalid (for example, if 'a' is set to zero for a quadratic or if x₁ equals x₂), informative message boxes appear to guide the user.
* The interface is organized so that different tasks are separated, and all inputs are clearly labeled.

# Output
* The roots of the quadratic equation are displayed in the 'Roots' label (real or complex case handled).
* The computed slope for the quadratic is shown as 'Slope at x₀'.
* The slope between two points is shown as 'Slope (m)'.
