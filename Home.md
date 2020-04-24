## Physical Design

### Introduction
RespiraWorks is a 501(c)(3) non-profit organization with over 100 contributors worldwide working to rapidly develop, manufacture, and deploy a low-cost and open-source ventilator for communities under-served by the global supply chain.
Most low-cost ventilator designs tackle the 'bridge' - how to keep a patient alive for 6-8 hours of closely monitored care until they can be transitioned to a full ventilator. However COVID-19 patients require lung-protective adaptive ventilation strategies, and require ventilator support for days to weeks.
Our product provides these essential features with an open-source design, an IEC-conformant quality process, and an optimized BOM for sourcing and manufacture worldwide. These parts of the world will deal with COVID-19 for longer, with less healthcare, and a larger deficit of medical devices. RespiraWorks provides solutions for these communities where existing manufacturers cannot.

### Design Objectives
- Design and build a ventilator that provides the level of care required for effectively treating COVID-19 patients.
- Have the right modes and controls.
- Provide the right feedback for caregivers to set those modes and controls.
- The design must be sourceable, and buildable in a repeatable fashion.
- Keep the unit material cost under $500
- Limit the waste of limited consumables (O2, filters)
### Requirements
-   Requirements are controlled [here](https://docs.google.com/spreadsheets/d/1XAo2LKQBSAnemD73kKWN7G7QsSLVRSNY9SQNuliBCzY/edit#gid=354541250)
-   Provide PRVC (pressure regulated volume controlled) mode
	-   Fully autonomous
	-   Closed loop control of pressure to track a machine-forced breathing cycle
	-   Adjust cycle parameters to meet a target tidal volume (liters per minute through the patient)
-   Provide ACV (assist controlled ventilation)
-   Permit user control of mode parameters
	-   PRVC: PIP, PEEP, I:E, RR, Target TV
	-   AC: Assist sensitivity, PIP, PEEP, I:E, Target TV
-   Display feedback to the therapist of patient lung condition
-   Sound alerts and alarms triggered by machine or patient condition
### System Architecture
<img src="rw_system.PNG">

### Pneumatic Circuit
<img src="RespiraWorks Ventilator Overview.png">

### Electrical Circuit
<img src="rw_ee_ckt.PNG">
