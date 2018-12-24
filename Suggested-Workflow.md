# Developing Your 1st Draft in cyborg:

One of the benefits of using a framework like cyborg is that it should help you quickly bang out your first draft - hopefully a very functional first draft. The reason I call it a first draft is that as any season progresses designs change, specs change, goals change and hardware changes, but with a robot in front of you, or simply with a design in front of you, you should be able to get started quickly. And when changes do need to be made, they should be easy to make quickly and safely. Much of the structure of cyborg is imposed specifically to allow for changes to elements of the program with minimal impact on other elements of the program. I'm going to suggest an approach to putting together a cyborg program that I expect to delve deeper into with a walk through of the CBFRCRobot2019 code. 

Of course the first thing you need is rough design of the robot that you will be writing code for. This does not need to be detailed at first, but you should know basically if you're throwing things or if you'll have a lift. You will probably have a drivetrain, but if haven't decided between west coast drive or mecanum - no problem - we'll work that out later. The first thing you'll need to do is decide what you are going to want the robot to do. Things like drive, lift, or shoot. I will use a specific PowerUp robot as an example. That robot had a modified kit chassis, two independent lifts, and a left and right wheeled intake. 

### Control Data
Right off the bat we know that we need to provide Control Data that will tell the robot to drive, raise and lower each lift, and move cubes in and out of the intake (as well as rotate the cubes if they don't get picked up squarely). The drive is simple. For starters there is a CBStdDriveControlData class built into the framework. You don't have to use this, but let's. There is also a data class CBLiftControlData that we can use - one for each lift. Finally, if we consider what the intake does, it basically uses the intake wheels to move the cube forward or back and rotate left and right. That sounds an awful lot like what a standard drivetrain does, so we can use that same CBStdDriveControlData class for our intake control data. Now we can define our ControlData class. 

```java
/**
 * This class holds the data used by the Controllers to 
 * actually control the hardware. It is the interface 
 * between the Logic and Hardware Layers. 
 * Define and initialize all of the fields required to
 * pass information to the controllers.
 */
public class ControlData extends CBControlData {

    /**
     * Initialize the driveData field with standard
     * drive control data
     */
    public CBStdDriveControlData drivetrain = new CBStdDriveControlData();

    /**
     * The CBLiftControlData class is pre-defined to provide
     * data for the CBLiftController class and as such is 
     * a drop-in which allows us to rapidly implement a variety 
     * of lift (or other reciprocating) configurations.
     * 
     * It is used here twice since the robot being implemented
     * has two independant lifts. 
     */
    public CBLiftControlData mainLift = new CBLiftControlData();
    public CBLiftControlData intakeLift = new CBLiftControlData();

    /**
     * The intake control data is using a drivetrain control data
     * class since the required action for the intake strongly
     * parallels that of a drivetrain (forward, back, turn left, 
     * turn right).
     */
    public CBStdDriveControlData intake = new CBStdDriveControlData();

    public ControlData() {
    }
}
```

So far we don't know how we're doing these things. We don't know what motor controllers we'll be using or even what kind of drivetrain we're going to have, but we can define the high level controls we need to operate the hardware. I'm just trying to _run through_ this here, there will be many more details in the walk-through. 

### Request Data
The next thing we should look at is what information we'll use to decide how to control the robot. This is a combination of the sensor data we'll have available and what the intelligence controlling the robot will be providing. This is called our Request Data. I refer to "the intelligence" because it doesn't (shouldn't) matter whether that intelligence is our driver/operators or an Autonomous routine. It could even be some Autonomous routine that runs during Teleop to assist the driver/operators in performing difficult operations like using robot vision to aim at a target when the robot is across the field. In our PowerUp example the commands coming from the intelligence parallel the Control Data commands to the hardware. 

We can use two instances of the CBStdDriveRequestData class for the drivetrain and intake. Again we're not locked into this but it can make our lives easier. For the lifts, lets simply add some up and down requests. Since the lifts are independent we would have two up fields and two down fields. If you have a lot of buttons (or a button box) you might choose to add some requests for specific heights. These would simply be boolean (true/false) fields (one for each height) in the RequestData class. Also I'm being careful about calling them fields (and not buttons) because they are just data that indicate requests for the robot to do something. They will likely be tied to buttons for Teleop, but Autonomous could use them as well. 

We now need to add our sensor data. This gets a little specific to the physical design, so you may be able to rough some of this out or it may have to wait until later. I will be adding the encoders and limit switches for the robot I'll be implementing, as well as, some extra data values we'll use later.  

```java
/**
 * This class holds the data used by the Behaviors to 
 * decide what the robot should do. It is the inbound
 * interface between the Hardware and Logic Layers. 
 *
 * Define and initialize all of the fields required to
 * pass information to the Behaviors.
 */
public class RequestData extends CBRequestData {

    /**
     * Drivetrain
     */
    public CBStdDriveRequestData drivetrain = new CBStdDriveRequestData();

    /**
     * These fields represent requests that would be
     * made of the robot by the operator.  
     */
    public boolean shootCube;
    public boolean intakeLiftUp;
    public boolean intakeLiftDown;
    public boolean mainLiftUp;
    public boolean mainLIftDown;
    public CBStdDriveRequestData intake = new CBStdDriveRequestData();

    /**
     * These fields represent hardware sensors.
     */
    public double mainLiftEncoderValue;
    public boolean mainLiftLimitValue;
    public double drivetrainLeftEncoderValue;
    public double drivetrainRightEncoderValue;
    public double drivetrainAverageEncoderValue;
    public double robotAngle;

    /** 
     * These fields represent information 
     * gathered from the FMS/Dashboard 
     */
    public String gameSpecificMessage;
    public char fieldPosition;
    public String autoSelection;
    public char nearSwitchSide;

    public RequestData() {
    }
}
```

### Behaviors
Behaviors connect the RequestData and ControlData. Many behaviors can be quite simple. For example if the intelligence wants us to lift a lift, maybe we should just do that. We never want to have our robot break itself, just because we ask it to, but these safeties are generally left to the Controllers. Behaviors on the other hand are more about intent. Similarly, if one wants to drive fast, maybe that can simply get passed on to the Control Data. But if your robot is a little top heavy, maybe you want to limit the driving power/speed when the lifts are above a certain height. In this case, a behavior might limit the requested power/speed when passing the information on to the Control Data class. These behaviors can get much more complicated as well. In the case of auto aiming at a target, a single Request Data signal might be a boolean aimAtTarget, and the behavior would need to use PID control to adjust the robots position using vision data generated by a co-processor. Another case would be a single button that performed a complex sequence of events controlled by a state machine. All of this can be done and cyborg has tools to make them easier. Initially, you might want to start using "canned" behaviors if they exist like CBStdDriveBehavior (for both the drivetrain and the intake). There is a special type of Behavior for Autonomous. Autonomous Behaviors only run during Autonomous periods of the match and are used to replace the human Intelligence during this time. This will be addressed later. It is important to know that you can have many behaviors running at the same time. This allows you to use several canned behaviors in combination, or make your own, or mix and match. The key is that a behavior doesn't have to run your entire robot, so that separate functions can be coded and tested separately, which also increases the likelihood of reuse. The sample project I'm using contains three custom Teleop behaviors (two lift behaviors and one operator behavior) I have included one of the lift behaviors here as an example. The Autonomous behavior will be left for an entirely separate discussion.

```java
public class MainLiftBehavior extends CBBehavior {
    private RequestData rd = (RequestData)Cyborg.requestData;
    private ControlData cd = (ControlData)Cyborg.controlData;

    public MainLiftBehavior(Cyborg robot) {
        super(robot);

        // These are essentially static configurations of the lift
        // they can be set once and are generally never changed
        cd.mainLift.normDown = -0.5;
        cd.mainLift.slowDown = -0.2;
        cd.mainLift.normUp = 1.0;
        cd.mainLift.slowUp = 0.5;

        cd.mainLift.target.setActive(false);
        cd.mainLift.bottomMargin.setTarget(1000,10);
        cd.mainLift.bottomMargin.setActive(true);
        cd.mainLift.topMargin.setTarget(4000,10);
        cd.mainLift.topMargin.setActive(true);
        cd.mainLift.topEncoderLimit.setTarget(5000,0);
        cd.mainLift.topEncoderLimit.setActive(true);
    }

    @Override
    public void update() {
        super.update();

        cd.mainLift.requestUp = rd.mainLiftUp;
        cd.mainLift.requestDown = rd.mainLIftDown;
    }
}
```

### Devices
Next you need to define Devices for each physical or virtual device you will be using. These include Speed Controllers, Joystick Axes, Joystick Buttons, IMU's like the NavX, and even Contour Maps (output from a Grip pipeline). There are Device classes built into cyborg to represent many of these and they are registered with the system by adding them to cyborg's HardwareAdapter. There will be much more on this later, but for now understand that they are created simply (and only once regardless of how many places they are used). Dashboard Choosers are created as devices as well and then can be read simply like any other sensor. Every device needs to have a DeviceID defined for it which then needs to be initialized by adding the device class to the hardware adapter. The HardwareAdapter returns the DeviceID for that newly created device. A few examples are listed here. 

```java
public class RobotCB extends Cyborg {
 
...

    public static CBDeviceID
    //#region Device List...
    pdb, navx,

    // driver controls
    driveXAxis, driveYAxis, gyroLockButton,

    ...

        // Configure Hardware Adapter and Devices
        hardwareAdapter = new CBHardwareAdapter(this);
        //ha = hardwareAdapter;

        pdb = hardwareAdapter.add(
                new CBPDB()
        );

        navx = hardwareAdapter.add(
                new CBNavX(SPI.Port.kMXP)
        );

        // driver controls
        driveXAxis = hardwareAdapter.add(
                new CBAxis(driveStickID, 1)
                        .setDeadzone(0.1)
                        .setScale(-1.0)
        );
        driveYAxis = hardwareAdapter.add(
                new CBAxis(driveStickID, 0)
                        .setDeadzone(0.1)
                        .setScale(-1.0)
        );
        gyroLockButton = hardwareAdapter.add(
                new CBButton(driveStickID, 1)
        );

...
}
```

### Mappers
After defining our hardware, you can define your Mappers. Mappers collect data from devices (including driver joystick/button data), convert it to knowledge, and post it to the RequestData. You can write your own Mappers or use some of the built in Mappers like CBArcadeDriveMapper which will handle moving and shaping the data for you. It is very important to understand that Mappers fall into two categories TeleopMappers and SensorMappers. The difference is that TeleopMappers only run during Teleop periods of a match and that SensorMappers run all the time (even when the robot is disabled). This allows you to separate the Intelligence data from the rest of the data. In this way cyborg can control who/what is in charge of the robot at any given time, the Drivers/Operators or the Autonomous routines. The sample SensorMapper which also displays some diagnostics to the SmartDashboard is listed here. 

```java
public class SensorMapper extends CBSensorMapper {

    private RequestData rd;

    CBHardwareAdapter ha = Cyborg.hardwareAdapter;
    private CBEncoder mainLiftEncoder= ha.getEncoder(RobotCB.mainLiftEncoder);
    private CBDigitalInput mainLiftLimit = ha.getDigitalInput(RobotCB.mainLiftLimit);
    private CBEncoder intakeLiftEncoder = ha.getEncoder(RobotCB.intakeLiftEncoder);
    private CBEncoder drivetrainLeftEncoder = ha.getEncoder(RobotCB.dtLeftEncoder);
    private CBEncoder drivetrainRightEncoder = ha.getEncoder(RobotCB.dtRightEncoder);
    @SuppressWarnings("unchecked")
    private CBDashboardChooser<Character> fieldPosition = (CBDashboardChooser<Character>)ha.getDevice(RobotCB.fieldPosition);
    @SuppressWarnings("unchecked")
    private CBDashboardChooser<String> autoSelection = (CBDashboardChooser<String>)ha.getDevice(RobotCB.autoSelection);
    private CBNavX navx = ha.getNavX(RobotCB.navx);
    private CBTimingController dashboardTimer;

    public SensorMapper(Cyborg robot) {
        super(robot);
        this.robot = robot;
        rd = (RequestData)Cyborg.requestData;
        dashboardTimer = new CBTimingController()
            .setTiming(CBGameMode.anyPeriodic, 10);
    }

    @Override
    public void update() {
        
        rd.mainLiftEncoderValue = mainLiftEncoder.getDistance();
        rd.mainLiftLimitValue = mainLiftLimit.get();
        rd.drivetrainLeftEncoderValue = drivetrainLeftEncoder.getDistance();
        rd.drivetrainRightEncoderValue = drivetrainRightEncoder.getDistance();
        rd.drivetrainAverageEncoderValue = (rd.drivetrainLeftEncoderValue+rd.drivetrainRightEncoderValue)/2.0;
        rd.robotAngle = navx.getYaw();

        // FMS Data, Driver Station (Just to make things interesting lets try this pre-game only)
        if ((Cyborg.gameMode & CBGameMode.preGame)!=0) {
            rd.gameSpecificMessage = DriverStation.getInstance().getGameSpecificMessage();
            rd.fieldPosition = fieldPosition.getSelected();
            rd.autoSelection = autoSelection.getSelected();
            rd.nearSwitchSide = rd.gameSpecificMessage.charAt(0);
        }

        if(dashboardTimer.update().getState()) {
            SmartDashboard.putBoolean("mainLiftLimit", rd.mainLiftLimitValue);
            SmartDashboard.putNumber("mainLiftEncoder", rd.mainLiftEncoderValue);
            SmartDashboard.putNumber("intakeLiftEncoder", intakeLiftEncoder.getDistance());
            SmartDashboard.putNumber("drivetrainLeftEncoder", rd.drivetrainLeftEncoderValue);
            SmartDashboard.putNumber("drivetrainRightEncoder", rd.drivetrainRightEncoderValue);
            SmartDashboard.putString("AutoSelectedEcho", rd.autoSelection);
            SmartDashboard.putNumber("FieldPositionEcho", rd.fieldPosition);
        }
    }
}
```

### Controllers
The last components are Controllers. This is where the rubber hits the road so to speak. These modules take ControlData and use that information to control Devices like motor controllers, digital outputs, and pneumatics. There are some Controller classes for basic functions like drivetrains and lifts. (At the time of this writing the mecanum and swerve controllers are listed as Experimental.) Again some controllers will be very simple, others more complex. There are no custom controllers needed for this project, so no example is shown here. 

### Putting it all together
One difference between standard FRC programs and cyborg programs is that when using cyborg you are defining how your robot works, and not filling "periodic" functions with specifics about what it needs to do at any given instant. The philosophy is about defining the robot and then letting it do it's own thing. The last piece of writing your robot code is essentially "building" the robot in code.

To do this you add the components defined above in the cyborgInit() function. Yes that's not a typo, the code goes in cyborgInit, because again, you're not telling the robot what to do now, you are defining the robot's structure and behavior. The robot will then simply respond to FMS signals, sensors, and driver/operator input from then on until the end of the match. Notice how the configuration of the the first CBDifferentialDriveController below directly parallels the structure and configuration of the physical drive train. 
 
A partial example is listed below.

```java
    @Override
    public void cyborgInit() {

        // data init
        requestData = new RequestData();
        controlData = new ControlData();

        defineDevices();
        defineMappers();
        defineControllers();
        defineBehaviors();
    }

    private void defineDevices() {
        // Configure Hardware Adapter and Devices
        hardwareAdapter = new CBHardwareAdapter(this);
        //ha = hardwareAdapter;

        pdb = hardwareAdapter.add(
                new CBPDB()
        );
    ...

    }

    private void defineMappers() {
        // setup teleop mappers
        this.addTeleOpMapper(
                new CBArcadeDriveMapper(this, requestData.drivetrain)
                        .setAxes(driveFwdAxis, null, driveRotAxis)
                        .setGyroLockButton(gyroLockButton)
        );

        // Here is a hack:
        // create a second "drivetrain" to operate the intake
        // because they work the same way...
        this.addTeleOpMapper(
                new CBArcadeDriveMapper(this, requestData.intake)
                        .setAxes(operFwdAxis, null, operRotAxis)
        );

        this.addTeleOpMapper(
                new OperatorMapper(this)
        );

    ...
    }

    private void defineControllers() {
        // setup robot controllers
        this.addRobotController(
                new CBDifferentialDriveController(this, controlData.drivetrain)
                        .addLeftDriveModule(
                                new CBDriveModule(new CB2DVector(-1, 0), 0)                                        
                                        .addSpeedControllerArray(
                                                new CBSimpleSpeedControllerArray()
                                                        .setDriveMode(CBEnums.CBDriveMode.Power)
                                                        .addSpeedController(dtFrontLeftMotor)
                                                        .addSpeedController(dtBackLeftMotor)
                                                        .setEncoder(dtLeftEncoder)
                                                        .setErrorCorrection(
                                                                new CBPIDErrorCorrection()
                                                                        .setConstants(new double[]{1.5, 0, 0.0015}
                                                                        )
                                                        )
                                        )
                        )
                        .addRightDriveModule(
                                new CBDriveModule(new CB2DVector(1, 0), 180)
                                        .addSpeedControllerArray(
                                                new CBSimpleSpeedControllerArray()
                                                        .setDriveMode(CBEnums.CBDriveMode.Power)
                                                        .addSpeedController(dtFrontRightMotor)
                                                        .addSpeedController(dtBackRightMotor)
                                                        .setEncoder(dtRightEncoder)
                                                        .setErrorCorrection(
                                                                new CBPIDErrorCorrection()
                                                                        .setConstants(new double[]{1.5, 0, 0.0015}
                                                                        )
                                                        )
                                        )
                        )
        );

    ...

        // main lift controller definition
        this.addRobotController(
                // hardware configurations are done here.
                // there are other "soft" configurations done in the behavior
                // that include margins (which trigger slow motion)
                // and in this case a encoder based top limit
                new CBLiftController(this, 
                        controlData.mainLift, 
                        new CBSimpleSpeedControllerArray()
                                .addSpeedController(mainLiftMotorFront)
                                .setDriveMode(CBEnums.CBDriveMode.Power)
                        )
                        // set a lower limit switch. this is a hard limit
                        .setBottomLimit(mainLiftLimit)
                        // set the encoder for the lift
                        .setEncoder(mainLiftEncoder)
        );

    ...

    }

    private void defineBehaviors() {
        // setup behaviors
        this.addBehavior(
                new CBStdDriveBehavior(this, 
                        requestData.drivetrain, 
                        controlData.drivetrain)
        );
        this.addBehavior(new MainLiftBehavior(this));
        this.addBehavior(new IntakeLiftBehavior(this));

        // while this looks like a drivetrain, its an intake.
        this.addBehavior(
                new CBStdDriveBehavior(this, 
                        requestData.intake, 
                        controlData.intake)
        );

        this.addBehavior(new OperatorBehavior(this));
    }
```   

### Summary
That may sound like a lot to do and it's not nothing, but much of this is very straight forward so it should not take long or be too difficult. There are several factors that will make this very reasonable. First while there are several steps, each one is "bite-sized". Because there should be (especially as time moves on) many pre-canned routines that are either part of cyborg or other items written by you, so it should become quite easy to complete a robot. And best of all, once all of the basic stuff is functional, you should have time to do the really cool stuff that will really set your team apart. 