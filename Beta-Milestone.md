# How to use this page
This is an up-to-date snapshot of requirements for the Beta milestone. Ideally, it should also allow you to get up-to-date state of its implementation.

* If you learn of a requirement that's not mentioned here, edit the page. Make sure to reference the source of the requirement (eg. a Slack thread, personal communication etc).
* If you learn that something is not a requirement, edit the page.
* If you find yourself wondering about a requirement, find out the answer (eg. ask on Slack) and edit the page.

# Dates

TODO - when do we want to deliver Beta? Ethan mentioned ~6-8 weeks.

# Objectives

TODO - this needs to be expanded and clarified.

Beta will functionally implement most of what the final version needs to have, lacking only completeness of validation, regulatory documentation etc. This includes:

* New ventilation modes supported by the controller and in the GUI
* Other device functionality, such as alarms and self-test mode
* A new GUI, developed by ICS

Functional requirements are based on a variety of standards and regulations and will be managed in the Valispace tool.

As well as much more robust testing and debugging:
* A debugging interface - ability for developers to debug what's going on in more detail than the user-facing GUI provides
* Continuous Integration that runs tests on a real device:
  * Running unit tests against a device - which is also critical for validating the correctness of the HAL
  * Running integration tests against a full ventilator assembly
* Continuous Integration that builds a GUI image for RPi
* Simulation testing of the controller against a ventilator model in Modelica

The above is a raw draft, there is still much planning to do.

# Requirements

TBD

# Issue hotlists

TBD

# Brain dump, to be sorted and reorganized into sections above

We also need:
* Calibration tools/modes for subsystems
* Validation testing plans for specific subsystems (this might be software or additional documentation overhead)
* Listing and managing the software-specific risks (note: this work is underway [here](https://docs.google.com/spreadsheets/d/1qlTV5HqxnhlJXuhbSsEIfU-YwnN6PzgASv9_2dc5-cM/edit?usp=sharing) by jam@)
* We need a software architecture review

Specific software designs needed:
* A design for alarm management ([Slack thread](https://respiraworks.slack.com/archives/C0100SF3N5T/p1589153203185000))
* A design for controller self-test mode ([Slack thread](https://respiraworks.slack.com/archives/C0100SF3N5T/p1589153203185000))