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
  - This only requires knowing the gear ratios and 

# Comparison between velocity (% output) and position control

- Velocity controls allows us to ignore any slop in the gearing/assembly for rotating the turret since we directly use the lime light vision to verify if we are on target
  - Super easy to program
  - We also don't need to have perfect encoder homing since we only use the encoder position for soft limits instead of aligning with the target
- Position control means our calibration for when the limelight target is in line with the must be nearly perfect since we will essentially be rotating the turret "blindly"
  - More difficult to program
  - Position control would require us to map a `tx` degree value to an encoder position amount and add that amount to the current encoder position
  - This isn't inherently bad, but I can't see how this would be better than velocity control






