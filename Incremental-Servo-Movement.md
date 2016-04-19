## Incremental servo movement
At the very top
```
double servoPosition;
long nextTick = System.currentTimeMillis();
int servoArrayCount = 9;
```

Inside the game loop
```
double[] servoArray = {0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0};
        if (gamepad1.dpad_up) {
            if (System.currentTimeMillis() >= nextTick) {
                if (servoArrayCount < servoArray.length - 1) {
                    servoArrayCount++;
                    myServo.setPosition(servoArray[servoArrayCount]);
                    nextTick = System.currentTimeMillis() + 150;
                }
            }
        }

        if (gamepad1.dpad_down) {
            if (System.currentTimeMillis() >= nextTick) {
                if (servoArrayCount > 0) {
                    servoArrayCount--;
                    myServo.setPosition(servoArray[servoArrayCount]);
                    nextTick = System.currentTimeMillis() + 150;
                }
            }
        }
```