# Objectives
- Provide a physical POC for demonstration and review with medical experts
- Provide a platform for continuous engineering experimentation

# Requirements
- Must have a minimal GUI that can display pressure trace, flow trace, volume trace.
- Must communicate pressure trace parameters from UI to Arduino.
- Must not crash irrecoverably or self-destruct.

# Excluded
- Does not need to accept input via GUI.
- Does not need to be O2 compliant.
- Flow/volume traces do not need to be right, just look right.

# Sub-milestones (for more specific requirements)
- Controller: https://github.com/RespiraWorks/VentilatorSoftware/milestone/4
- GUI: https://github.com/RespiraWorks/VentilatorSoftware/milestone/1
- Common (e.g. UART): https://github.com/RespiraWorks/VentilatorSoftware/milestone/6

# N.B. Still some ambiguity over how to minimally initiate user input. Random ideas:
- Reflash Arduino with different parameters, over the USB connection.
- Have a secret button or switch to toggle between different modes.
- Actually implement user input on the GUI.