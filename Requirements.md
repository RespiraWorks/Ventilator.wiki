This page is the index for the ventilator's software requirements.

The requirements here are a subset of the [canonical top-level requirements](https://docs.google.com/document/d/18nqg36VkDUn594jnHEbXHlZkW_4Bj2x9HIhAgLesSlw/edit#heading=h.hns1phejm63q).

# Alpha milestone

The first milestone we're aiming for right now is Alpha - see requirements [here](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Alpha-milestone).

# Post-alpha requirements

For milestones after Alpha, there are additional internal requirements. An incomplete list, produced by Eugene, Justin, Martin on Apr 25:

* Support Alarms (controller computes the alarms and communicates them to the GUI, GUI displays them etc)
* Some level of unit testing for the [PID module](https://github.com/RespiraWorks/VentilatorSoftware/blob/cf2285691d1d8c5ca9e68444230e01d5110fd29f/controller/src/pid.cpp) (the heart of the system - the module that implements pressure control logic, see also [this issue](https://github.com/RespiraWorks/VentilatorSoftware/issues/17))
* Simulated integration testing of physical scenarios such as "patient is hooked up" etc
  * We have a sub-team of folks from Modelon who hang out on [#modelica](https://app.slack.com/client/T0102KRCH5M/C011HUP75EJ) and build a model of the system (ventilator + patient + controller) in Modelica, a language for simulating physical systems. We want to integrate our Controller with that model so we can simulate what would happen if the real ventilator was being controlled by it. See [these meeting notes](https://docs.google.com/document/d/14lrTVcYuuUii7QTvuJJneex-_uKSHQ33Hg9CR5pOARo/edit#heading=h.cpwphjtw2hj8) for more.
* Persistence on Flash (what to do if controller resets - start from blank slate? recover control state?)
* Regulatory documentation for FDA approval (@dburhnam is on it) - see [these notes](https://docs.google.com/document/d/14lrTVcYuuUii7QTvuJJneex-_uKSHQ33Hg9CR5pOARo/edit#heading=h.dispr3j9lih) for more
  * One of the parts of it is Software risk analysis - see [this spreadsheet](https://docs.google.com/spreadsheets/d/1qlTV5HqxnhlJXuhbSsEIfU-YwnN6PzgASv9_2dc5-cM/edit?usp=sharing) by jam@
