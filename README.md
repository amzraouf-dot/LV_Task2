Mechanical switches do not produce a clean transition from LOW to HIGH when pressed.
Instead, the contacts bounce and cause very fast fluctuations between 0 and 1 within a few milliseconds.
If not handled, the microcontroller will see these bounces as multiple presses even though the user only pressed once.

To ensure only one valid press is detected:
When a press is detected (input goes HIGH), the software introduces a short delay (e.g., 20 ms).
After this delay, the button state is checked again.
If it is still HIGH → the press is considered valid.
If it went back LOW → it was just noise from bouncing.
After a valid press is registered, the program waits until the button is released before accepting another press.
This guarantees one LED toggle per physical press.
