This is a proposed technical design for the alarm subsystem of the ventilator GUI, in response to https://github.com/RespiraWorks/VentilatorSoftware/issues/306.

Almost all alarms will be computed and displayed in the GUI. An exception is the "GUI unresponsive" buzzer alarm implemented on the controller. The current document focuses solely on the GUI-computed alarms.

Specifically, the following is in scope for this document:
* Terminology common across the alarm subsystem
* The internal representation of alarm subsystem state in C++
* Principles of how it can be wired up with GUI elements for reading (rendering) and writing (changing parameters, deactivating alarms)

The following is out of scope:
* The full set of alarms and precise triggering conditions
* The look-and-feel of alarm management in the GUI

## Concepts

TBD

## Principles

TBD

## C++ representation

TBD