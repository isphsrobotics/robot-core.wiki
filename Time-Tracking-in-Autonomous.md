The way we did it last year:

* a `double` time tracker variable is set to `System.currentTimeMillis()+`[milliseconds you want to wait]
* a `while` loop is set to while `System.currentTimeMillis()` is less than the time tracker, `{ ..code.. }`

Example:

```java
double timeTracker = System.currentTimeMillis() + 1552;
while (System.currentTimeMillis() < timeTracker) {
    motorLeft.setPower(1.0);
    motorRight.setPower(1.0);
}
```