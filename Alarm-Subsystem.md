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

ISO-60601-8 ([here](https://drive.google.com/file/d/1wr9WwpoUfvIk1hiBeBqECrA6jUgHHmgL/view?usp=sharing)) defines some very useful terminology and principles for alarm management, which we will use and slightly extend. Terms below are in more informal language than in the standard.

**Alarm** - an entity representing the management of detecting a hazardous condition and presenting it to the operator. Groups together the Condition, Occurrence(s) and Signals.

**Alarm condition** - the predicate determining whether a hazardous condition currently exists, e.g. "average PIP over last 3 breaths is too high". This predicate is a pure boolean function of alarm parameters and system state history, and is not affected by alarm suppressions.

**Alarm occurrence** - a continuous time interval in which an alarm condition is met - from the moment the condition transitioned 0->1, to the moment it transitions back to 0. An alarm can have at most 1 occurrence at the same time.

**Alarm signal** - something the UI presents to the user that lets them know about an alarm occurrence: e.g. changing the visuals of some UI elements, or buzzing. In the end, the UI presents all alarms via a bunch of signals.

There are different types of signals: **Audio** and **Visual** signals, they are treated differently. There also can be more than one type of Audio signal, and more than one type of Visual signal for an alarm. One alarm Occurrence may trigger several Signals - e.g. both visual and audial, or several different visual signals. Different signal types are differently affected by Suppressions, e.g. "audio pause" pauses only audio signals.

The GUI does not just exactly present the union of active signals from each alarm - it is more complex:
* There can be only one audio signal played at the same time
* If several signals should affect the state of a UI element (e.g. background color of a sensor widget), the highest-priority one wins.

Signals are tied to occurrences but with a few gimmicks:
* A signal may in some cases be generated after a **Signal generation delay** from the moment the Occurrence begins.
* There are **Latching** and **Non-Latching** signals. Latching signals are started by the occurrence and ended manually by a RESET. Non-latching signals automatically stop when the condition stops.

**Suppression** - an action by the operator that makes there be fewer signals going on, eg. because they believe an alarm occurrence is a false positive, or if they have taken action on it and no longer need to be notified. There are several types of suppressions:
  * **ALARM OFF** and **ALARM PAUSE** - suppresses all signals from an alarm, respectively indefinitely (until the suppression is lifted) and for a specified time. Applies to signals from all occurrences of this alarm.
  * **AUDIO OFF** and **AUDIO PAUSE** - suppresses just the audio signals from an alarm. Also applies to all occurrences.
  * **GLOBAL AUDIO PAUSE** (not in the standard, but in our system requirements) - suppresses audio signals from all alarms for a specified time. Ditto.
  * **ACKNOWLEDGE** and **Timed ACKNOWLEDGE** - suppresses the audio signal from the _current_ occurrence of the alarm. In the former case, the suppression ends when the occurrence ends. In the latter case, it ends after a specified time (or when the occurrence ends).
  * **RESET** - suppresses a Latching signal when its Condition is not met.

## Principles

TBD

## C++ representation

TBD