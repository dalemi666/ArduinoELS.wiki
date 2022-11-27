Welcome to the ArduinoELS wiki!

My first work on GitHub will be to translate all my variables name and comments fro Italian to English

# VIDEO
[ArduinoELS video 1](https://www.youtube.com/watch?v=R2N3Vt5ZQ9w) <br>
[ArduinoELS video 2](https://www.youtube.com/watch?v=t7haTgEgzCQ)

# BOM
* 1 x Arduino UNO
* 1 x Pololu H-Bridge, ex. 18v15 or similar with PWM/DIR mode supported [Pololu 18v15](https://www.pololu.com/product/755)
* 2 x Encoder [AMT102](https://www.digikey.it/it/products/detail/cui-devices/AMT102-V/827015)
* 1 x Brushed DC motor
* 1 x DC power supply

# SCHEMATIC
## Pinout
![ELS](https://user-images.githubusercontent.com/25441511/204033951-a2404f00-a3ef-43c4-b2ea-ec37c6baa256.png)

* GPIO (2, 4)                        --> Quadrature encoder (lathe spindle) input (A, B)
* GPIO (3, 5)                        --> Quadrature encoder (servo motor tool feeder) input (A, B)
* GPIO (10, 11)                      --> H-Bridge (DIR, PWM)
* 5 Volt output from H-Bridge BEC to --> Arduino UNO and encoders
* H-Bridge outputs (A, B)            --> Servo motor power lines 

# HARDWARE SETTINGS
* AMT102 Encoders resolution set to 48 cpr --> [AMT102-V-datasheet.pdf](https://github.com/dalemi666/ArduinoELS/files/10098056/AMT102-V-datasheet.pdf)


# DESCRIPTION
Work in progress..



