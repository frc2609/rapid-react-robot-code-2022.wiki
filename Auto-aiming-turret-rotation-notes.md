# The current control method being used

- % output control of the rotate motor
- Using `Motor.set()` to move the rotate motor
  - `Motor.set()` sets the % output of the motor using a range of `±1.0`
- Using a simple control loop that only has proportional term (`kP`) to adjust turret rotation position to align with upper hub

# Tuning for current control method

- I think can tune `kP` further to get quicker response without oscillation
- Need to figure out what the required value is for `Motor.set()` to overcome friction and add that to my control loop
  - This should improve steady state error
- Also need to add in an error tolerance to tell motor to stop or else turret will never settle due to the added term to overcome friction
- Might be able to scale the `tx` value to range `±1.0`and raise it to some power to adjust the curve of power
  - ![desmos graph showing different powers with range restricted to [0, 1]](https://user-images.githubusercontent.com/16625917/158265701-2179ad6e-169c-4cd6-8105-81015ecc22ba.png)

# Alternative method for auto turret rotation

- Position control of the rotate motor
- Use built in SparkMax PID and use `PID.SetReference(<some-value>, ControlType.KPosition)`
  - Note: There should be no benefit in using `ControlType.kVelocity` with the built in SparkMax PID (The Motor.set() functionality should be functionally identical)
- Need to figure out the mapping of limelight `tx` degree value to motor encoder position

# Comparison between velocity or position control

- 





