The UI runs on a 1024x600 touchscreen. There are no external buttons or anything.

The UI requirements below come from several sources:
* Original mock-ups (the black-and-white mockups included [here](https://www.ics.com/blog/ics-joins-respiraworks-on-ventilator-project))
* [ICS prototype](http://demo.ics.com/ventilatorui-demo/) that was built based on the mock-ups
* [This paper](https://ccforum.biomedcentral.com/articles/10.1186/s13054-016-1431-1) and [this demo](https://www.youtube.com/watch?v=BT3snJ1Hm2s)

The list below is incomplete and possibly wrong in some ways. The better source of truth is [Valispace](Using-Valispace), but it is also not that great at the time of writing. Proceed with caution.

Overall UI flow:
* On startup, ventilator is in **self-test mode**. It performs a set of checks and reports on the status.
  * Some checks are automatic: eg check that a certain tube is not blocked (turn on the blower, check that output flow sensor detects some flow)
  * Some checks are manual: eg for "the buzzer works" it needs to turn on the buzzer and ask user whether it's audible.
  * The full set of checks is not yet known and generally open-ended.
  * Checks should include guidance on how to fix if it failed.
  * A bunch of details: eg should you be able to perform self-test only on startup or at any time? Should you confirm that patient is not connected? Should device refuse to operate if a check fails?
* We support several **ventilation modes**: Command Pressure (device commands all breaths), Pressure Assist (device detects inhale effort and helps that breath, but also initiates breaths if patient doesn't), CPAP with O2 therapy (light constant positive O2-saturated air pressure, non-invasive).
  * Each mode has several parameters defining it, e.g. Respiratory Rate, PIP (Peak Inspiratory Pressure), PEEP (Positive End-Expiratory Pressure), FiO2 (O2 percentage).
  * Ventilation parameters must be confirmed before taking effect.
  * In each mode we display real-time graphs of several measured values: pressure, flow, volume.
  * We also display instant readings of these values
  * All or almost all values have a "commanded" and "measured" value. E.g. ventilator tries to achieve a certain PIP - this is the "commanded" value - but what it actually achieves is the "measured" value. If they're too far off, this is bad and usually triggers an alarm.
* We have a bunch of **alarms**.
  * The main alarm types are "measured value too far from commanded value" and "the device is in a bad state" (eg some tube disconnected, battery low etc).
  * A good way to display the "measured value off" alarm is to color the wrong value's background
  * Alarms are indicated visually and sometimes audially too.
  * Alarms have several different priorities: low, medium, high (buzzer), and apparently really high (continuous beep).
  * Alarms can be suppressed in several ways: eg. cancel a particular alarm, suspend all audial alarms for 2 minutes, etc.
  * At any moment the GUI must display the highest-priority alarm.
  * You should be able to see all active alarms
* We have **event logs** (optional for 0.2 I think)
  * They include all alarm-related events, all parameter-related events (parameter changes), start/stop ventilation etc
* We have **non-functional requirements**
  * The screen resolution is 1024x600
  * Things must be visible from a certain distance
  * Errors can kill a patient, and the UI is used by overworked staff. It is very important to design for minimizing chance of human error.
  * Consider the likely working conditions - eg maybe we need a dark and a light theme? Or maybe not.
  * The UI should be colorblind-friendly, at least for elements where discerning the color is safety-critical.

