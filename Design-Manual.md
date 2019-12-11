## App Summary and Manual with Screenshots

This Wiki page serves as both a summary of the Scientific Calculator app and a user manual.

Firstly, note that the app consists of three activities:
1. Welcome Activity
2. Calculator Activity
3. User Guide Activity

## Welcome Activity

![welcomeactivity](https://github.com/DaoyuanYang/ScientificCalculator/blob/master/welcomeactivity.png)

The Welcome activity is shown when the user starts the app.
The purpose of the activity is to welcome the user to the app before they use the main calculator activity. 
The design of the activity is as follows:

1. (Top) Text saying "Welcome to the Calculator App!"
2. (Middle) Button "Go to Calculator" to access the main calculator activity.
3. (Bottom) Signatures of app authors (Nicholas Burrell and Daoyuan Yang), as well as text showing the app version and release date.

A space-themed image was included as part of the background to make the activity more visually interesting. This image was referenced in the Statement of Originality.

## Calculator Activity

![calculatorActivity](https://github.com/DaoyuanYang/ScientificCalculator/blob/master/calculatorActivity.png)

The Calculator activity is shown once the user clicks "Go to Calculator Activity".
The activity is where users will spend the vast majority of their time.
This activity allows users to:

1. Use buttons on a scientific keyboard to input a mathematical expression. The scientific keyboard allows mathematical functions to be inputted (for example trigonometric, logarithmic, and exponential functions). The calculator buttons are explained in detail on this page.
2. Evaluate the inputted mathematical expression with correct parsing and execution. Order of operations is as expected (BOMDAS). Parentheses — that is, `(` and `)` — work as intended, ensuring the bracketed expressions are evaluated first. Clicking the `=` button will evaluate the expression and display the decimal result or a message to the user (for example, an error message such as 'Input Error').
3. Edit equations after they are evaluated and recompute the result. After `=` was pressed, the mathematical expression can be edited by clicking one of the following buttons: either of the arrow keys (`◀` or `▶`), the backspace key `⌫`, or a simple operator (`+`, `-`, `*`, `/`). Clicking a different input button directly after clicking `=` will instead start a new mathematical expression.
4. Input user-defined functions that can be used multiple times. Editing and using functions is explained in detail below.
5. Save and load user-defined functions. Pausing or closing the app will automatically save user-defined functions into the app storage. Entering the Calculator activity will automatically load the user-defined functions from the calculator internal storage.

**Calculator Buttons**

The buttons included in the calculator activity are as follows:

• Digits: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`.

• Decimal point: `.` Used for entering decimal values e.g. 8.247.

• Basic operators: `+`, `-`, `*`, `/`. Used for addition, subtraction, multiplication, division respectively.

• Parentheses: `(`, `)`. Expressions in parentheses are evaluated first. Parentheses are also  used to contain the arguments of functions.

• Trigonometric functions: `sin`, `cos`, `tan`, `sin-1`, `cos-1`, `tan-1`. Standard trigonometric functions with the latter 3 referring to the inverse trigonometric functions.

• Options: `SHIFT`, `DRG`. SHIFT makes clicking buttons use their secondary function (text above the button rather than on the button). SHIFT is de-selected after a button with a secondary function is clicked. SHIFT is active if shown to the right of either 'DEG' or 'RAD' in the top left hand corner of the display. Clicking DRG changes whether the trigonometric functions use degrees or radians.

• Constants: `pi`, `e`. pi is 3.141592653589793 and e is 2.718281828459045.

• Logarithms: `ln(x)`, `log(10, x)`, `log(x, y)`. ln(x) is the natural logarithm. log(10, x) computes log-base 10. log(x, y) computes a logarithm of base x separated with a comma from the result.

• Exponents: `10^x`, `x^2`, `x^y`. Input 10^(), ^2, ^() where '^' is used to denote raising to a power.

• Roots: `sqrt`, `cubroot`. Used for computing square root and cube root.

• User Guide: `HELP'. Used to enter the User Guide activity, which contains basic information on how to use the app. This Wiki page remains as the main user manual, however. 

• Miscellaneous: `abs`, `mod`, `Ran#`. Used for computing absolute value, modulus (remainder) and a random number from 0 to 1 of five decimal places.

• User-Defined Functions: `EDIT_F`, `USE_F`, `,`, `x`, `y`, `z`, `SAVE_F` (the last four only appear during edit mode). EDIT_F enters edit-mode, where a new function can be defined. x, y, z are variables that can be included in the function. SAVE_F is used for saving the function. USE_F is used to select a function to use and the comma is used to separate the arguments of a function.

• Last Answer: `ANS`. Contains the decimal result of the last-computed expression.

• Clear or Edit Input: `AC`, `◀`, `▶`, `⌫`. AC clears the mathematical expression. ⌫ deletes the last character from the inputted expression, while the arrow keys are used for changing where the cursor lies in the user expression.

**Editing and Using User-Defined Functions**

![editfunction](https://github.com/DaoyuanYang/ScientificCalculator/blob/master/editfunction.png)

Functions are defined by first clicking `EDIT_F` button, which shows a dialog where users can pick one of six functions (f0 to f5) to edit. Clicking one of the functions will change the calculator to 'edit mode' where text above the expression input will change to 'Editing f$:' to remind the user they are in edit-mode. Entering edit mode will keep the previous mathematical expression unless it contains a user-defined function or `ANS`, as these cannot be used in user-defined functions Functions are inputted with the same scientific keyboard as before, but with four new buttons that appear in edit mode: `x`, `y`, `z`, and `SAVE_F`.

The function inputted can have between 0 and 3 variables. 'x', 'y', and 'z' are the three variables that can be used in the functions. A function with 0 variables would be simply entering a mathematical expression as the function (e.g. '3' or 'cos(45)'), while a function with 3 variables would include 'x', 'y', and 'z'. Functions are saved by clicking the `SAVE_F` button or the `=` button. The user will receive a message "Edited f$!" (where $ is replaced with 0, 1, 2, 3, 4, or 5), which means that the function was successfully edited and saved. Edit-mode is automatically exited.

Functions can be saved even if they are incorrect, but some processing takes place to ensure the functions behave as expected. Notably, if a single-variable equation was entered, the single-variable is always saved as 'x' (even if only 'y' or 'z' was used). For a double-variable equation, this is always saved as using 'x' and 'y' (f(y,z) and f(x,z) would both be saved as f(x,y)). Variables are always shifted backwards towards the start of the alphabet (e.g. the 'y's in f(y,z) would become 'x's and the 'z's would become 'y's).

Functions are called by pressing the `USE_F` button and clicking which function to use. Function arguments are separated using the comma button, and they always correspond to the variables in alphabetical order (e.g. f0(), f0(x), f0(x,y) or f0(x,y,z) if f0 was selected). Supplying the wrong number of function arguments will return an Input Error message. Note that multiple user-defined functions can be used in one mathematical expression, and an argument of a user-defined function can even be a user-defined function.

**Error Messages**

Attempting to evaluate an expression will sometimes return one of the following errors.

• Input Error (most common error when there is an issue with the user input; for example, when too few or too many arguments are supplied to a function; or, when there is a syntax error such as parentheses are not all closed).

• NaN (the expression is undefined, even though it may be syntactically correct; for example, sqrt(-1), ln(-1)). 

• Infinity (for example, positive result was too great for calculator e.g. 8^999999).

• -Infinity (for example, negative result was too great for calculator e.g. -(8^999999)).

![UserGuide](https://github.com/DaoyuanYang/ScientificCalculator/blob/master/UserGuide.png)
The User Guide activity is shown when the user clicks the `HELP` button in the Calculator activity.
This activity gives basic information on how to use the app. This Wiki page remains as the main user manual, however. 
The page includes a button to return to the Calculator activity.

## App Works on Different Devices

The app has been coded so that it works successfully on different Android devices; that is, devices with different screen sizes and different aspect ratios. 