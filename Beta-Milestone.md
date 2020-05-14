# How to use this page
This is an up-to-date snapshot of requirements for the Beta milestone. Ideally, it should also allow you to get up-to-date state of its implementation.

* If you learn of a requirement that's not mentioned here, edit the page. Make sure to reference the source of the requirement (eg. a Slack thread, personal communication etc).
* If you learn that something is not a requirement, edit the page.
* If you find yourself wondering about a requirement, find out the answer (eg. ask on Slack) and edit the page.

# Dates

Begin testing: July 1
End testing: Aug 31
Capstone achievement - critical design review that verifies the requirements compliance matrix

# Objectives

TODO - this needs to be expanded and clarified.
* Functionally complete
* Test infrastructure - how to test functional requirements
* Documentation infrastructure - propagating test results through reports
* 

Beta will functionally implement most of what the final version needs to have, lacking only completeness of validation, regulatory documentation etc. This includes:

* New ventilation modes supported by the controller and in the GUI (AC and PSV)
* Other device functionality, such as alarms and self-test mode, debug interface
* A new GUI, developed by ICS

As well as much more robust testing and debugging:
* A debugging interface - ability for developers to debug what's going on in more detail than the user-facing GUI provides
* Continuous Integration that runs tests on a real device:
  * Running unit tests against a device - which is also critical for validating the correctness of the HAL
  * Running integration tests against a full ventilator assembly
* Continuous Integration that builds a GUI image for RPi
* Simulation testing of the controller against a ventilator model in Modelica

The above is a raw draft, there is still much planning to do.

# Requirements

## Functional requirements

Functional requirements are based on a variety of standards and regulations and will be managed in the Valispace tool. [This doc](https://docs.google.com/document/d/18nqg36VkDUn594jnHEbXHlZkW_4Bj2x9HIhAgLesSlw/edit#heading=h.hns1phejm63q) is the top-level index of these requirements. Look at "System requirements". As of May 13, Software requirements are being discussed [here](https://docs.google.com/spreadsheets/d/1YrEav55_uxZ-TiyRyuloUBfCu_i24GubZoLCKv5SxVE/edit#gid=0). As of May 13, both system and software requirements are still being refined.

# Issue hotlists

TBD

# Brain dump, to be sorted and reorganized into sections above

We also need:
* Architecture / preliminary design review
* Calibration tools/modes for subsystems
* Validation testing plans for specific subsystems (this might be software or additional documentation overhead)
* Listing and managing the software-specific risks (note: this work is underway [here](https://docs.google.com/spreadsheets/d/1qlTV5HqxnhlJXuhbSsEIfU-YwnN6PzgASv9_2dc5-cM/edit?usp=sharing) by jam@)
* We need a software architecture review
* We need 1 or 2 people to help physical design team publish their content on github and document things in a colleague- and people-friendly way

Specific software designs needed:
* A design for alarm management ([Slack thread](https://respiraworks.slack.com/archives/C0100SF3N5T/p1589153203185000))
* A design for controller self-test mode ([Slack thread](https://respiraworks.slack.com/archives/C0100SF3N5T/p1589153203185000))
* Persistence (what to do if controller resets - start from blank slate? recover control state?)

## Simulated testing

We need simulated integration testing of physical scenarios such as "patient is hooked up" etc.

We have a sub-team of folks from Modelon who hang out on [#modelica](https://app.slack.com/client/T0102KRCH5M/C011HUP75EJ) and build a model of the system (ventilator + patient + controller) in Modelica, a language for simulating physical systems. We want to integrate our Controller with that model so we can simulate what would happen if the real ventilator was being controlled by it. See [these meeting notes](https://docs.google.com/document/d/14lrTVcYuuUii7QTvuJJneex-_uKSHQ33Hg9CR5pOARo/edit#heading=h.cpwphjtw2hj8) for more.

Can we check in regularly against Modelica to gain confidence that we're meeting functional requirements?

Contact persons:
* On Modelica side, John Batteh and Elizabeth Hillstrom.
* On Software side, Eugene Kirpichov

## Regulatory documentation

We need to start preparing our regulatory documentation. Specifically, we need to meet standards XXX YYY ZZZ.

@dburhnam gave a presentation about this - see [these notes](https://docs.google.com/document/d/14lrTVcYuuUii7QTvuJJneex-_uKSHQ33Hg9CR5pOARo/edit#heading=h.dispr3j9lih) for more.

One of the parts of it is Software risk analysis - see [this spreadsheet](https://docs.google.com/spreadsheets/d/1qlTV5HqxnhlJXuhbSsEIfU-YwnN6PzgASv9_2dc5-cM/edit?usp=sharing) by jam@
