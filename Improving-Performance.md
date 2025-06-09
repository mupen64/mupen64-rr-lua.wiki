Emulator performance is crucial in an efficient TASing workflow. 

This page details some tips for improving performance.


# Increase or disable seek savestate interval

![image](https://github.com/user-attachments/assets/06aeb735-21f4-4d5f-b63b-ff0e88ade610)

If you notice the emulator slowing down too much during playback or recording, try increasing the seek savestate interval to a higher number like `300`.

If you don't use the piano roll or the seeker, seek savestates can be disabled by setting the interval to 0.

# Enable ROM cache

![image](https://github.com/user-attachments/assets/c7d34713-3d3a-478f-85f6-ee6106f63c82)

![image](https://github.com/user-attachments/assets/f79e0bdb-24bc-4604-849f-a56b3edc8dc4)

If you often find yourself waiting for the emulator to reset, this option can help, as it improves the ROM loading times with its benefits being proportional to the ROM size.

When developing romhacks or in a situation where ROM contents change often, this option should be disabled.

# Increase fast-forward skip frequency

![image](https://github.com/user-attachments/assets/7f4d2d7e-9fb7-498c-b5f6-844fa8ed7667)

![image](https://github.com/user-attachments/assets/a28f748e-b3e6-4e5d-b47b-0c1f1481eba9)

Increasing the fast-forward skip frequency is generally the best way to squeeze more performance out of the emulator. 

Set it to `0` for the fastest emulation.

# Plugin Choice

Use the [officially supported Plugins](https://github.com/mupen64/mupen64-rr-lua/wiki/Ecosystem#plugins).
