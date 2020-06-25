# 04/30
Attendees: @brmurray @esc-works @neelfirst @inceptionev @ebhillstrom @sosaysthecaptain @tplusr @sglow Pallavi David C (add yourself if I missed you, sorry!)

Notes:
build team update
- wiring diagram from edwin, test this afternoon
- ethan made solenoid low-side fet control with flyback

fans
- steve tested moog, hefty heatsink, 20 A per 0.25 sec for full speed
- keeps cool compared to chinese blower, but same performance otherwise
- elizabeth: does it have an intake port? yes
- edwin: testing continuous flow with valves, reliability? testing now
- testing at 80 Lpm, status?
- hit max PIP in 0.25 seconds, needed for edge cases (high PIP/PEEP, high RR)
- marc: pinch valve should be reliable. has not done any testing
- marc: valve design is probably fine, tubing though will dictate performance
- not sure if its 22mm or not, caution for alpha builders, some tubing on hand is very stiff

sourcing
- reaching out to medical colleges doing bm testing
- JHU, Georgetown, GWU, Virg Common University, also Maryland University
- neel has done UCSF
- edwin: stanford/SFGH - https://ventilator.stanford.edu
- bryan: Cal/UCSF Benioff <-> terence
- bryan: Kaiser
- pallavi: private companies: Thermo-Fischer, Genentech
sourcing
- github issues -> excel workflow setup

med research: noninvasive ventilation
- many different forms, from nasal cannula to papr
- has a high risk of aerosolization, esp bipap/cpap
- moreso than ET intubation?
- it seems people lean towards nasal cannula > bipap/cpap
- try to keep flow rates a bit low to reduce aerosolization (30-40 Lpm)
Notes collected here
- https://docs.google.com/document/d/1e6GhitN4ZnQjkBDDH7diDuMVEuDr04g3fdiDYTqH3Nw/mobilebasic
- http://rc.rcjournal.com/content/61/4/529 (This paper notes delivered FiO2 in nasal cannula matches predictions better than std vents)

o2 mixing
- no way to avoid blower in o2 stream for 100% fio2
- there was an original design approach to fill up inspiratory line with 100% fio2 while patient exhales
- no validation on that (elizabeth)
- edwin: we could try to validate our blower for 100% o2, but what is the protocol
* action: how to demonstrate a fan is safe at 100% o2

long-lead
- injection molding for filter housing + patient filters
-- consists of filter
-- patient connectors
-- hold-down part
- other candidate is pinch valve: pending testing on #5
- blowers from tk fan, this is long lead as well, samples 5/20
- appear to be identical to micronel blower that RED team has tested (mainstream ventilator component)

ACTIONS
* this week: test blower with valves, reach decision point between continuous fan with valve or variable speed valve
* look at stepper motor after the fact
* venturi testing no longer priority, testing at the Port is going well (edwin)
* action: how to demonstrate a fan is safe at 100% o2 (https://github.com/RespiraWorks/PhysicalDesign/issues/34)
* action: other o2 compliant parts required for oxygen mixing (https://github.com/RespiraWorks/PhysicalDesign/issues/4)
* NB #4 is blocked by #5
* terence et al - sourcing to establish GH issues -> excel workflow for parts tracking

# 04/23
Attendees: @esc-works @neelfirst @tijanim @inceptionev @sosaysthecaptain @ebhillstrom
James B David C Pallavi Roberto @sglow (need your github tags)

Reviewed team structure, major thanks to @ebhillstrom for putting it together
https://docs.google.com/document/d/1j9x2gJ5YY6WqAizgd_FMhJi_y25CMgCJIQHKYvDhW60/edit#

Notes
- need for a build and test team? Bryan Murray as lead? Let's ask him.
- More assistance for Pallavi in med research.
- More assistance in manufacturing and sourcing. Reach out to JC Vincent.
- David C offers automated EOL identification for EE and Assembly BOMs
- Do we need another team for testing, or can we push into Quality? --> build/test team, see above

Github Issue Tracker review: https://github.com/orgs/RespiraWorks/projects/2
- Issues are primarily generated in https://github.com/RespiraWorks/PhysicalDesign
- find a github issues guide, some best practices to bring ppl up to speed
- Good work by @ebhillstrom to create labels (and colors!) to match the team structure
- Good system level view, it's ok if individual teams make their own trackers
e.g. https://github.com/RespiraWorks/pcbreathe/issues/

General best practice:
- make an issue! more issues are better. even if they're dumb and you cancel them later.
- get a friend to confirm it is implemented! watch each other's backs.
- leave an artifact (Slack links are fine) demonstrating the issue is complete.

Edwin:
How do issues relate to requirements? How to tie req docs to issues? Can reqs turn into issues with linkage?
JIRA would be ideal for this, but would require re-implementation.

Actions
- Neel: request recruiting for med research
- Neel: ask Bryan if willing to be build lead
- Neel: revive effort with Daniel to 1) create single source of truth for requirements 2) link to issues
setup notifications channel

Priority item discussion
- https://github.com/RespiraWorks/PhysicalDesign/issues/11
-- Marc showed his exhaust flow control design. Cautious optimism here. Assigned #11 to @sosaysthecaptain
- https://github.com/RespiraWorks/PhysicalDesign/issues/5
-- Edwin proposes hard stop on development by 5/1.
-- Stephen Glow to test MOOG fan tomorrow (4/24).
- https://github.com/RespiraWorks/PhysicalDesign/issues/9
-- Ethan: most likely a venturi design, but final parameters are still in play.
-- Edwin: going to test a new design tomorrow (missed notation on this part)