# 2024
Below is information on superstructure controls implemented in 2024

* Pivot: feedforward trapezoidal motion profiling with PID control
* Rollers: feedforward trapezoidal motion profiling
* Elevator: feedforward trapezoidal motion profiling with PID control
* Flywheel: feedforward 
* Combined logic for safe pivoting between the intake and shooter
> * We establish zones for positional ranges
> * Based on current and target zones, pivot setpoints are determined
> * Wrapping logic for the pivot positions ensures safe and optimal movement
* Velocity compensation for the robot’s velocity when shooting
> * Factor in the time it takes for the note to exit the robot and reach the speaker
> * Control drive yaw and shooter pivot angle 
> * Given that the note behaves like a frisbee, we abandoned the standard physics model for projectiles and experimentally derived equations to calculate the pivot angle based on distance from the speaker 

Maximizations of hardware
* Fused encoders that sync the values between the motor encoder and the CANcoder
> * Used to minimize and counteract backlash in the system and remain accurate even when the chain skips or the pivot behaves inaccurately or uncontrollably
* Voltage-compensated subsystems to avoid current spikes and allow for safe stalling regardless of battery voltage