# Managing requirements

We formally manage our product requirements (both hardware and software) in [Valispace](http://covent-19.valispace.com/). See pinned messages on `#requirements` for access.

## Are the requirements up to date?

Not yet, but we're trying to get there: many of them need clarification, many are missing, some may be vague or redundant. If something looks off, it probably is - please do your part to clarify it and edit the requirement - see below how.

## Where did they come from?

The **system requirements** come from a variety of sources: ISO standards (TODO which ones?), ventilator manuals (TODO which ones?).

The **software requirements** are a result of people from the Software team analyzing the system requirements from their perspective and mapping them onto the software architecture (TODO we should have a page about software architecture).

As of writing (May 19), system requirements have been transferred from [this spreadsheet](https://drive.google.com/file/d/1HgBBUELFsKxpqV9qQ_b9u50Z6b0gqHHX/view?usp=sharing) and software requirements from [this spreadsheet](https://docs.google.com/spreadsheets/d/1YrEav55_uxZ-TiyRyuloUBfCu_i24GubZoLCKv5SxVE/edit#gid=0) to Valispace. There is a top-level requirements index document [here](https://docs.google.com/document/d/18nqg36VkDUn594jnHEbXHlZkW_4Bj2x9HIhAgLesSlw/edit#heading=h.7d6o03ezbpqo) which contains a few other categories of requirements that haven't been transferred to Valispace.

TODO Where did the other ones come from?

## How will we know that they are correct and complete?

TODO How?

## How will I know when a requirement changes?

TODO How?

## I have a general question about managing requirements

Ask it on `#requirements`. (TODO: Are there more detailed places where one should go with more specific questions? Eg. hardware requirements, legal requirements, what to do if you need to talk to a doctor to clarify something?)

## I need to clarify an existing requirement

Use the Valispace "discussion" feature on the respective requirement.
TODO: Describe the feature in more detail, e.g. will I get a notification if somebody responds? Will I get a notification if somebody asks a question about a requirement I added?

## Which requirements are higher-priority?

TODO

# Unresolved questions

In addition to the explicitly listed questions on each requirement, a few recurring themes implicitly apply to almost every requirement.

* For all requirements we need to know which modes are they relevant to
  * TODO How will we represent this in Valispace?

* Many requirements talk about displaying a value, or a value being within certain bounds. It is often unclear whether the value is an instant sensor reading, a computation from the most recent breath, a time series thereof, or an average over some window (time-delimited or breath-delimited)
  * TODO Audit all such requirements and clarify them.

* Many values can be "commanded" (i.e. the device is trying to achieve a specific value) and "measured" (i.e. we can measure what value has actually been achieved). In some requirements it is unclear which modality it is talking about.
  * TODO Apply either "commanded" or "measured" to all magnitudes in all requirements.

* Requirements for device performance (how quickly and how precisely the device should achieve commanded values of different parameters) are incomplete. There is a catch-all of 10% (TODO insert ID for this requirement).
  * TODO Identify such requirements for all necessary parameters

# Milestones

(TODO this should probably just be a separate page)

We have completed and successfully demonstrated the [Alpha Milestone](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Alpha-milestone).

Currently we're working towards the [Beta Milestone](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Beta-Milestone).

