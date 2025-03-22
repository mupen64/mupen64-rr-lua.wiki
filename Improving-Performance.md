Emulator performance is crucial in an efficient TASing workflow. 

This page details some tips for improving performance.


# Increase or disable seek savestate interval

![image](https://github.com/user-attachments/assets/06aeb735-21f4-4d5f-b63b-ff0e88ade610)

If you notice the emulator slowing down too much during playback or recording, try increasing the seek savestate interval to a higher number like `300`.

If you don't use the piano roll or the seeker, seek savestates can be disabled by setting the interval to 0.

# Enable Async Executor

![image](https://github.com/user-attachments/assets/7865142d-2729-4974-a32a-88fd105dd6cf)

The Async Executor lowers general interaction latency and should be turned on whenever possible.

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

The current choice of plugins for an optimal balance between stability and performance is as follows:

![image](https://github.com/user-attachments/assets/cb688bbd-bec3-4097-aa35-704d10f5e4cb)

For better performance but reduced stability, GLideN64 can be used.

For TASing workloads which don't use the [[Piano Roll|Piano Roll]], [TASInput](https://github.com/Mupen64-Rewrite/TASInput) can be used.

A new alternative to the Mupen64 HLE RSP Plugin is the Mupen64 port of the [Mupen64plus RSP plugin](https://github.com/Aurumaker72/mupen64plus-rsp-hle).

