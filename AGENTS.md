# FTC OctoQuad Agent Guide

Use this guide when adding or changing OctoQuad hardware support in this FTC
project. The OctoQuad repository contains examples for several platforms; this
guide distills the FTC-relevant hardware, driver, and calibration practices.
Follow the OctoQuad datasheet and localizer quickstart for model-specific
details, and inspect this repo's current SDK version and existing TeamCode
before implementing anything. This checkout currently uses FTC SDK 9.2.0.

## Identify the board and driver first

- The OctoQuad has eight configurable encoder channels. Quadrature channels
  decode relative encoders; pulse-width channels read PWM-style absolute
  encoders. The FTC Edition communicates with the Control/Expansion Hub over
  I2C.
- Match the driver to the board firmware. DigitalChickenLabs' FTC guide says
  the SDK's built-in `OctoQuad` driver supports firmware v2; firmware v3 needs
  the supplied `OctoQuadFWv3` driver. The FTC Edition MK2 ships with v3 and
  cannot be downgraded to v2. An MK1 can be upgraded from v2 to v3.
- Do not mix the SDK `OctoQuad` type/configuration with `OctoQuadFWv3`. For
  v3, copy the upstream `OctoQuadFWv3.java` into `TeamCode`, retain its MIT
  copyright and license notice, configure the device as **OctoQuad FW v3**,
  and retrieve it with `hardwareMap.get(OctoQuadFWv3.class, "octoquad")`.
  The name must match the Robot Configuration.
- Read and report the firmware version during commissioning. Re-check the
  upstream driver and SDK release notes when versions change; do not assume a
  driver or firmware detail from another season still applies.

## Electrical and channel setup

- Treat the OctoQuad's logic, power, and encoder inputs as **3.3 V only**. It is
  not 5 V tolerant. Check the datasheet for the exact board revision and
  wiring; never connect a 5 V signal or supply based on guesswork.
- The v3 FTC driver uses the OctoQuad's I2C address (`0x30`) and configures the
  hub bus for 400 kHz. Avoid introducing a second device at the same address
  or changing bus settings without a specific, tested reason.
- Channel indices are `0` through `7`. Channels `0–3` and `4–7` are configured
  in banks. Choose a bank mode that matches the actual wiring; a wrong mode can
  make a correctly wired encoder appear dead.
- Keep channel-to-function mapping in clearly named constants or one hardware
  configuration location. Do not scatter unexplained numeric port indices
  through OpModes.
- Establish encoder direction empirically by moving the robot or wheel in a
  known direction. For the v3 driver, use
  `setSingleEncoderDirection(port, direction)`. When the built-in absolute
  localizer uses a tracking wheel, configure direction in the OctoQuad itself;
  negating a value later in robot code does not tell the localizer the wheel's
  direction.

## Reading encoder data reliably

- Prefer one bulk I2C read per control cycle over separate reads for each
  channel. For v3, use `readAllEncoderData(...)`; when also using the built-in
  localizer, `readLocalizerDataAndAllEncoderData(...)` reads both blocks in one
  transaction. Reuse data-block objects in a loop to avoid needless
  allocations.
- Firmware v3 data blocks include a CRC result. Use encoder values only when
  `EncoderDataBlock.crcOk` is true. For localizer data, require
  `LocalizerDataBlock.isPoseDataValid()` (CRC good **and** status `RUNNING`).
  Discard a bad packet rather than driving from corrupted or stale values;
  count/report CRC failures and use a bounded retry if appropriate.
- The encoder positions are signed counts. Keep units explicit when converting
  counts to distance. Velocity depends on the configured sampling interval;
  don't label raw velocity as counts per second without applying the correct
  interval conversion.
- Set velocity sample intervals to fit the control task: a longer interval
  gives smoother/higher-resolution velocity but adds latency. The v3 driver
  accepts 1–255 ms for encoder channels. Avoid extra I2C traffic in a tight
  loop; tune telemetry update frequency separately from sensor sampling.
- For PWM absolute encoders, use pulse-width mode only on the correct bank.
  Configure each encoder's measured minimum and maximum pulse widths before
  relying on velocity or wrap tracking; do not assume nominal limits match
  every physical encoder. Wrap tracking changes reset behavior: resetting its
  channel resets the wrap accumulator, not the absolute pulse-width position.

## Using the firmware v3 absolute localizer

The on-board IMU and absolute localizer are intended for the FTC Edition MK2.
Read the [Localizer Quickstart Guide](https://github.com/DigitalChickenLabs/OctoQuad/blob/master/documentation/OctoQuad%20Localizer%20Quickstart%20Guide.pdf)
before configuring or calibrating it.

- Set the X/Y tracking-wheel ports, encoder directions, measured ticks/mm,
  tracking-center-point offsets, heading scalar, and velocity interval from
  the real robot's geometry and calibration. The constants in upstream sample
  OpModes are examples, not defaults to copy.
- Measure ticks/mm by pushing the robot a known distance and dividing measured
  counts by that distance. Use the quickstart's coordinate convention for X/Y
  and TCP offsets. Use the supplied heading-scalar calibration OpMode instead
  of guessing a correction factor.
- Apply all localizer parameters before calling
  `resetLocalizerAndCalibrateIMU()`. The reset applies the settings, resets the
  pose, and starts IMU calibration; it does **not** wait for calibration to
  finish. Keep the robot still during calibration and wait for
  `getLocalizerStatus() == RUNNING`, while honoring stop requests and reporting
  a clear error if the localizer does not become ready.
- Do not recalibrate/reset the localizer in the active control loop. Read a
  `LocalizerDataBlock` in bulk and only use it when
  `isPoseDataValid()` is true. Its pose is in millimeters and radians; its
  translational/angular velocities are in mm/s and rad/s.
- `setLocalizerPose(...)` and `setLocalizerHeading(...)` intentionally change
  the reported pose. Use them only for a deliberate, documented relocalization
  (for example, a validated vision correction), not as a workaround for
  incorrect wheel directions or calibration.

## Resets, persistence, and firmware updates

- Use `resetSinglePosition` or `resetAllPositions` to zero relative encoder
  counts. These are not the same as resetting the localizer pose or resetting
  the device.
- Many channel parameters are volatile across power cycles. Use
  `saveParametersToFlash()` only when persistent settings are intentional;
  otherwise configure them in code at startup. Avoid writing flash
  repeatedly. Verify the effect of each parameter on the current firmware.
- Treat `resetEverything()` as a device-wide service operation, not normal
  OpMode initialization. Do not substitute it for resetting encoder counts.
- Flash only official firmware intended for the exact board/model and follow
  the vendor procedure. The upstream firmware guide warns that unofficial
  firmware can permanently damage the OctoQuad or connected devices.

## Commissioning and debugging

1. Verify the configured device type/name and firmware version, then confirm
   the selected bank mode and physical channel assignments.
2. With the robot safely supported, move one encoder at a time and verify the
   expected port, direction, position change, and velocity. Test each
   odometry axis with known robot motion before enabling autonomous use.
3. For the localizer, verify calibration status and heading axis, then test
   known straight-line X/Y movement and rotation against the quickstart's
   frame convention. Recalibrate measured values instead of compensating with
   unexplained signs or offsets in downstream code.
4. Surface CRC errors, firmware/status faults, and timeouts in telemetry or
   logs. Do not silently replace invalid sensor data with plausible values.
   If CRC errors recur, inspect I2C wiring, ESD/noise exposure, and motor
   switching noise; the upstream example notes that electrical noise can
   corrupt I2C transfers.
5. Keep hardware reads and calibration in an OpMode's normal lifecycle.
   Respect `opModeIsActive()`, `opModeInInit()`, and stop requests; don't block
   forever waiting for hardware.

## Upstream references

- [OctoQuad overview and electrical notes](https://github.com/DigitalChickenLabs/OctoQuad#readme)
- [FTC integration and firmware compatibility](https://github.com/DigitalChickenLabs/OctoQuad/blob/master/code_examples/FTC/README.md)
- [Firmware v3 FTC driver](https://github.com/DigitalChickenLabs/OctoQuad/blob/master/code_examples/FTC/OctoQuadFWv3.java)
- [FTC localizer test OpMode](https://github.com/DigitalChickenLabs/OctoQuad/blob/master/code_examples/FTC/LocalizerTest.java)
- [Deadwheel calibration OpMode](https://github.com/DigitalChickenLabs/OctoQuad/blob/master/code_examples/FTC/DeadwheelCalibrator.java)
- [Heading-scalar calibration OpMode](https://github.com/DigitalChickenLabs/OctoQuad/blob/master/code_examples/FTC/HeadingScalarCalibrator.java)
- [Official firmware files and flashing guidance](https://github.com/DigitalChickenLabs/OctoQuad/tree/master/firmware)
- [FTC SDK `SensorOctoQuad` example](https://github.com/FIRST-Tech-Challenge/FtcRobotController/blob/master/FtcRobotController/src/main/java/org/firstinspires/ftc/robotcontroller/external/samples/SensorOctoQuad.java)
- [This repo's TeamCode guidance](TeamCode/src/main/java/org/firstinspires/ftc/teamcode/readme.md)
