This repository was designed as a guide to help people code an LCD with an I2c chip using an AVR toolchain and an Arduino. I created two C files named display_name and blink_dashes, which are the same files other than the main function. There are nine functions in each file before the main function, which are used to code the main function. The purpose of each function is displayed below. The display_name file is able to display any string on the LCD, and the blink_dashes file will blink a string on and off each second. 

i2c_init - Initializes the I2C communication by setting up the bit rate register (TWBR) and the prescaler (TWSR).

i2c_start - Sends a start condition on the I2C bus to begin a transmission.

i2c_stop - Sends a stop condition to release the I2C bus after transmission.

i2c_write - Sends a byte of data over the I2C bus.

lcd_send - Sends a byte to the LCD. Depending on the mode, this byte can be a command or data.

lcd_write_char - Sends a character to the LCD to be displayed.

lcd_command - Sends a command to the LCD, such as clearing the display or setting the cursor position.

lcd_init - Initializes the LCD display settings.

lcd_print - Prints a string to the LCD.


Blink Video Link
https://youtu.be/X5hFBFUAlVY

Name Video Link
https://youtu.be/xYcaRkWgxic