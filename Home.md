# Build status

[![Build Status](https://travis-ci.com/RespiraWorks/VentilatorSoftware.svg?branch=master)](https://travis-ci.com/RespiraWorks/VentilatorSoftware)

# What is this?

This is software for the RespiraWorks open source ventilator. Read more here:
  * [Website](https://respira.works/)
  * [GoFundMe page](https://www.gofundme.com/f/open-source-pandemic-ventilator)

It is a “monorepo” in that it contains all the code that will be deployed to different devices. This is an easier way to deal with shared and tightly coupled code. 

# Do you want to contribute?

* Read all of this before you begin working on something!
* Join our slack by contacting us through the main [website](https://respira.works/).
* Review the overall project [onboarding doc](https://www.notion.so/RespiraWorks-Pandemic-Ventilator-4f79e20b0f0a49d09ed76c335937c753)
* Join [our github organization](https://github.com/RespiraWorks) by contacting your team lead or Martin Shetty at one of the #software channels. They might be away from their computer, so you have a better chance if you post publicly.
* Review [notes](https://drive.google.com/drive/folders/14e9RMxeEx8YFvoj0tjlXQuwQz6LpCtYE) on software architecture
* Choose an area of work below
* Look at what issues are urgent and/or selected for development on our [project board](https://github.com/orgs/RespiraWorks/projects/1). If you are unable to access it, make sure you’ve been added to our organization as described above.
* If you think you are sitting around with nothing to do and your talent is going to waste, say something to Martin, or if need be, go directly to Ethan.
* If you think we are doing something wrong, say it! Same deal. We are trying to get a tremendous effort under way at breakneck speeds, so we should be aware of our mistakes ASAP.
* Try to have fun! 🍻

# Team organization and process

## Requirements

Please see [here](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Requirements).

## Sub-teams

| Area  | Lead  | Channel  | Upcoming milestones  |
|---|---|---|---|
| Testing/integration/deployment  | Hugh Francis `@hhff` | #devops | [Issues](https://docs.google.com/document/d/194k2I6yN-dEmmOXRY2X1TDbMbRIrK-CFOLG_lCxkUDg/edit) |
| Cycle controller  | Justin Lebar `@jlebar` |  #software-controller | [Alpha/controller](https://github.com/RespiraWorks/VentilatorSoftware/milestone/4)<br> [Alpha/common](https://github.com/RespiraWorks/VentilatorSoftware/milestone/6) |
| Graphical interface  | Riley Wilbur `@rwilbur` | #software-gui  | [Alpha/GUI](https://github.com/RespiraWorks/VentilatorSoftware/milestone/1)  |
| Algorithm development | (tentative) Daniel Burnham<br>Maybe talk to Martin and Ethan as well | #software-controller | [Current rough sketch](https://docs.google.com/presentation/d/1DA1BQlCj8wNv60pGGzrldPfZBmr6WAH4WbrD4W7i43U/edit?usp=sharing) |

## Regular meetings

The software team has weekly meetings on Wed 1pm PST on Zoom, contact Curtis to be added to the invite, or follow the `#software` channel. Meetings notes from that and other software-related meetings are kept [here](https://docs.google.com/document/d/14lrTVcYuuUii7QTvuJJneex-_uKSHQ33Hg9CR5pOARo/edit?pli=1).

## Development workflow

We follow a trunk workflow and try to log decisions in tickets as much as possible. Please see the [workflow guidelines](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Workflow-&-Processes), [ticket](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Creating-&-managing-issues) and [branch](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Branch-naming-&-commit-messages) guidelines.

We have Github events (PRs open/close, issues) connected to `#software-notifications` on Slack.

# Code structure

* `common` - code shared across controller and GUI (mostly UART communications)
* `controller` - stm32 code for hardware controller
* `gui` - graphical interface

[This document](https://docs.google.com/document/d/1hztIBu9DR52r0LQuIpt6DZByBLfXfJy21BGqk2F34g8/edit) provides a write-up of controller architecture (written on Apr 20 - could be a bit out of date by the time you read this).

# Setting up your development environment

## Precommit hooks

Please install [pre-commit](http://pre-commit.com) and activate it for this
repository.  We use pre-commit to autoformat code and for other things. 

```
# Install pre-commit
$ brew install pre-commit
# OR
$ apt-get install pre-commit

# Then activate pre-commit in this repository.
$ pre-commit install
```

## Code style naming conventions

We had agreed to (almost) google style, where we have `ClassesLikeThis`, `methods_and_variables_like_this` and `member_variables_like_this_`.

# Cycle Controller

## PlatformIO

We use [platformio](https://platformio.org/) for building the controller code.  platformio has a CLI and an IDE.  You'll need the platformio CLI in order to build from the command-line, even if you also install the IDE.

 * Install CLI: https://docs.platformio.org/en/latest/core/installation.html#super-quick-mac-linux
 * Install IDE: https://docs.platformio.org/en/latest/integration/ide/vscode.html#installation

Here's a [video introduction](https://www.youtube.com/watch?v=EIkGTwLOD7o) to platformio.

PlatformIO works on Windows as well. You'll need to install [Atom](https://atom.io/), [Clang+LLVM](https://releases.llvm.org/download.html), and [Python](https://www.python.org/downloads/windows/). (Note: you may be asked to install Python 2.7, but PlatformIO works with Python 3.5+ as well, ostensibly.)

## Building and testing

After installing platformio, you should be able to build and test as follows.

```
$ ./test.sh
# This will run a few commands, such as "platformio run" and
# "platformio test -e native".
```

This is the same script that runs on our continuous integration server (Travis CI).
Run it frequently during development to catch errors/style violations early.

Sometimes PlatformIO can get into a bad state - e.g. if things don't build for you at `master`, try:

```
$ rm -rf .pio/
```

This used to be run and tested on arduino, but we have now transitioned to STM32.

## Running on the controller

Plug in the STM32 to your laptop, then ask platformio to list all devices connected.  You should see a USB serial port corresponding to your device.

```
$ pio device list
/dev/cu.usbserial-14220
-----------------------
Hardware ID: USB VID:PID=1A86:7523 LOCATION=20-2.2
Description: USB2.0-Serial
```

Now you can build and upload to the device:

```
$ pio run -t upload
```

If you get the following error, it means platformio was unable to find a connected device.

```
# This means pio couldn't find a device to upload to.  Check that it's connected?
Error: Please specify `upload_port` for environment or use global `--upload-port` option.
```
Alternatively, you can upload the firmware.elf and firmware.bin files to the controller as mounted USB storage device.

OK, but how do you know that this is *doing* anything?  You'd need to decode messages off the serial bus.  As of 2020-04-25 this is a work in progress; see e.g. https://github.com/RespiraWorks/VentilatorSoftware/commit/69ae546cbfaf76a98f0ae169581c22903381a4b2.  Ask Miceuz@ if you want to help build this.

# Graphical Interface

## Qtcreator

We're using the tool Qtcreator to create the qml layout file (main.qml) that is used to generate the graphical user interface. Note that any ressources (E.g. Images, other qml files) need to be referenced in the qml.qrc file.

## Installing Qt Dependencies

To install the necessary Qt dependencies, use:

```
sudo apt install build-essential qml-module-qtquick-controls2 qml-module-qtquick-layouts qtdeclarative5-dev qtquickcontrols2-5-dev libqt5quick* libqt5charts5-dev qt5-qmake qml-module-qtquick2 qt5-default qml-module-qtcharts
```

**Please note** that on the Rpi, we are currently using version 5.11.3 of Qt.

## Installing Qtcreator

To install Qtcreator, use:
```
sudo apt-get install qtcreator
```

## Building

To build the GUI code, move the the gui directory and type:
```
./build.sh
```

Upon a successful compilation, the executable file is accessible as:
```
./build/ProjectVentilatorGUI
```

If you are running the application remotely, via ssh for example, don't forget to set the display environment variable:
```
export DISPLAY=:0
```

## Screen resolution issues

The qml layout has been designed for a resolution of 1024x600, in case of the display defaulting to some other setting, this messes up the GUI layout. If this randomly happens to you (it did to me), add the following to the /boot/config.txt file on your Rpi.
```
hdmi_cvt=1024 600 60 3 0 0 0

# uncomment to force a specific HDMI mode (this will force VGA)
hdmi_group=2
hdmi_mode=87
```



# Recommended reading

* [Ventilator Glossary](https://github.com/RespiraWorks/VentilatorSoftware/wiki/Ventilator-Glossary) - a page on this wiki with a few of the most relevant terms for our project.
* [A brief for engineers, by a doctor, on hacking a ventilator for surge capacity in Covid19 patients.](https://docs.google.com/document/d/1sdrKYQ0mDOu4bJum6Fx6piRutIJovo7UqFKYHHxUD5A/edit#)
* Real Engineering - [A Guide To Designing Low-Cost Ventilators for COVID-19](https://www.youtube.com/watch?v=7vLPefHYWpY) (video)
* [Medical Ventilator System Basics](https://drive.google.com/uc?authuser=0&id=1ap5JnLrzNSyItdA-Lvj2OC2xq64Khzi3&export=download) - a detailed textbook about ventilators in general.
* [PB560 Ventilator User Manual](https://drive.google.com/file/d/1c22DZlXi3O16iRzCT10kCr0aw5KxQ7kP/view) - user manual for a particular ventilator.