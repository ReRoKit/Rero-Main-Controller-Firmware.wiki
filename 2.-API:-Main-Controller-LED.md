The LED on the rero main controller is a RGB LED and can be controlled independently.

**LED Register:**  
LEDR = Red LED
LEDG = Green LED
LEDB = Blue LED

**State:**  
1 = ON
0 = OFF

**Example:**

    // Set the LED to yellow colour.
    LEDR = 0;
    LEDG = 1;
    LEDB = 1;