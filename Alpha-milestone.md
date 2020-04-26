The alpha milestone is part of the project's overall [requirements](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Requirements).

# Objectives
* Provide a physical POC for demonstration and review with medical experts
  * TODO(Eugene): Get demo script from Edwin, so we can gauge it against the requirements below

* Provide a platform for continuous engineering experimentation
  * E.g. Edwin will want to play with the thing with a test lung. Ideally the software should be conductive to that, e.g. have the parameters adjustable via UI rather than baked in.

# Requirements

* Must have a minimal GUI that can display pressure trace, flow trace, volume trace.
  * [Per Ethan](https://respiraworks.slack.com/archives/C012H3G1GQ5/p1587857837002500): Flow/volume traces do not need to be right, just look right (e.g. use raw sensor outputs without calibration/smoothing - or absolute worst case, use synthetic data).

* Controller must implement Pressure Control (aka Command Pressure) mode
  * Defined in [this presentation slide](https://docs.google.com/presentation/d/1DA1BQlCj8wNv60pGGzrldPfZBmr6WAH4WbrD4W7i43U/edit#slide=id.g739b1a32cc_0_12), prototyped in [pid.cpp](https://github.com/RespiraWorks/VentilatorSoftware/blob/fee155d5d4e8fa029b2e83e4753cfaeb15b9b365/controller/src/pid.cpp), correct implementation tracked [here](https://github.com/RespiraWorks/VentilatorSoftware/issues/17)

* Must not crash irrecoverably or self-destruct.

# Excluded
- Does not need to accept input via GUI: controller can run fully autonomously, just tell the GUI what the sensors say.
- [Per Ethan](https://respiraworks.slack.com/archives/C012H3G1GQ5/p1587857837002500): Sensors do not need to be calibrated at device startup - for purposes of alpha, OK to calibrate once on a demo device and hard-code the parameters
- Does not need to be O2 compliant.
- Does not have to support alarms.

If you have further questions, ask on [#alpha-reqs](https://app.slack.com/client/T0102KRCH5M/C012H3G1GQ5/thread/C0100SF3N5T-1587858521.093800).

# Sub-milestones (for more specific requirements)
- Controller: https://github.com/RespiraWorks/VentilatorSoftware/milestone/4
- GUI: https://github.com/RespiraWorks/VentilatorSoftware/milestone/1
- Common (e.g. UART): https://github.com/RespiraWorks/VentilatorSoftware/milestone/6

# N.B. Still some ambiguity over how to minimally initiate user input. Random ideas:
- Reflash Arduino with different parameters, over the USB connection.
- Have a secret button or switch to toggle between different modes.
- Actually implement user input on the GUI.