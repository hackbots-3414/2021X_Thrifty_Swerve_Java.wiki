# For 6/2 (or Next Meeting)

## Code updates in 2021X_thirdcoast

On SparkMaxAzimuthImpl:

1. Add a `setTolerance()` on `pidController` in our constructor
2. Add `pidController.enableContinuousInput(0, 4096)`; also in constructor
3. May need to clamp our steering throttle output (50% maximum example):
`set(MathUtil.clamp(pid.calculate(encoder.getPosition(), setpoint), -0.5, 0.5));`
4. Need to return the CANCoder's `getAbsolutPosition()` for `SparkMaxAzimuthImpl.getAzumuthAbsolutePosition()`. 
Consider adding a mod by 4096 (this was the `& 0xFFF` in the TalonSRX implementation - maybe bitwise AND is faster in Java than mod (%)?).

Note that if we do not use ticks, the default is 0-360 degrees unsigned, and TalonSRX looks like it returns ticks, so rest of drive math may be using ticks too.

Create a CANCoderConfig in the SparkMaxAzimuthImpl constructor with some settings:
```
	configSensorCoefficient = 1 (to get 4096)
	SensorIntializationStrategy == BootToAbsolutePosition(1)
	configSensorDirection == true - test this, but our sensors are upside down based upon LED position
	May want to set configMagnetOffset per wheel to put "0" dead ahead; thirdcoast's tactic to load from Preferences effectively does this
	May want to set unitString = "ticks"; not sure if that actually affects operation 
```
Defaults:

| Type | Default Value |
| ---- | ------------- |
| SensorVelocityMeasPeriod | 	velocityMeasurementPeriod = SensorVelocityMeasPeriod.Period_100Ms |
| int |	velocityMeasurementWindow = 64 |
| AbsoluteSensorRange |	absoluteSensorRange = AbsoluteSensorRange.Unsigned_0_to_360 |
| double | magnetOffsetDegrees = 0 |
|	boolean |	sensorDirection = false |
|	SensorInitializationStrategy |	initializationStrategy = SensorInitializationStrategy.BootToZero |
|	double 	| sensorCoefficient = 360.0 / 4096.0 |
|	String 	| unitString = "deg" |
|	SensorTimeBase 	 | sensorTimeBase = SensorTimeBase.PerSecond |

From <http://www.ctr-electronics.com/downloads/api/java/html/classcom_1_1ctre_1_1phoenix_1_1sensors_1_1_c_a_n_coder_configuration.html> 

5. Check if we call `reset()` on `pidController` every time we're given a new setpoint?  We may need to override a method on our parent CANSparkMax.

From <https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html> 

**Once all this is done in 2021X_thirdcoast, build, do `.\gradlew publishToMavenLocal` in VS Code terminal**

***

## Confirm wheel and array position in Thrifty Swerve project
```
 * Wheels are a array numbered 0-3 from front to back, with even numbers on the left side when
 * facing forward.
```
From <https://github.com/hackbots-3414/2021X_thirdcoast/blob/SparkMaxRefactor/src/main/java/org/strykeforce/thirdcoast/swerve/SwerveDrive.java> 

As an array:

| Wheel	| Array Slot	| Drive Motor CAN ID	| Azimuth Motor CAN ID	| Azimuth CANCoder CAN ID |
| ----- | ----------    | ------------------    | --------------------  | ----------------------- |
| Left Front 	| 0	|	|	|
| Right Front	| 1	|	|	|
| Left Rear	| 2	|	|	|
| Right Rear	| 3	|	|	|

1. Adjust CAN IDs if necessary and complete the table above.
2. Update robot code to align with table.
3. Build / deploy.
4. Manually align robot wheels.
5. Enable teleop.  If wheels swivel, disable and realign.  
6. Hit button 4 on gamepad to save Preferences with revised "zero" positions.
7. Disable and continue with PID tuning.

## PID Tuning

Follow this guide: https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/tuning-pid-controller.html

FRC Characterization tools: https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-characterization/index.html#robot-characterization
