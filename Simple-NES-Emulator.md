![NES](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/NES-Console-Set.jpg/2880px-NES-Console-Set.jpg)

## Overview

For those not familiar with software emulation, an emulator is anything that allows programs and software written for some specific piece of hardware to work on another. An NES emulator seeks to perform all the various hardware functions that the original Nintendo Entertainment System does when a Read-Only Memory cartridge (ROM) is loaded, thereby allowing old games to run on virtually any hardware. This is done completely in software. Because the NES is relatively simple, it should be theoretically possible to have a working prototype with a game running by the end of the semester.

We have opted to write our emulator in C++ to take advantage of a class-based structure reflecting NES hardware architecture.

The source code for our project can be found [here](https://github.com/jedhamzawi/cs428-nes).

## Resources

As this has been done to death, documentation for the NES is very plentiful.

- [nesdev.org Comprehensive Documentation PDF](https://www.nesdev.org/NESDoc.pdf)
- [nesdev Wiki](https://www.nesdev.org/wiki/Nesdev)
- [General overview of NES Hardware](https://taywee.github.io/NerdyNights/nerdynights/nesarchitecture.html)

## Status Reports

- [Status Report #1 (February 4)](https://docs.google.com/spreadsheets/d/1hxnfTj0YZOPz8qNJPWzCnc8cryRi1L6h/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #2 (February 11)](https://docs.google.com/spreadsheets/d/1_WSfXC2VJzrZkpHL6JMfio1mEVqPVB05/edit?usp=share_link&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #3 (February 18)](https://docs.google.com/spreadsheets/d/1aKmcqgdVNKA6MCqsJcMQCaiCcpHJoKJe/edit?usp=share_link&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #4 (February 25)](https://docs.google.com/spreadsheets/d/1zWVXiCUZKWNuYw9Nm1d-09fHeFQoQrCK/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #5 (March 4)](https://docs.google.com/spreadsheets/d/1S4tcHTrzrI5hdjZEmSwSplG676JMejzs/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #6 (March 11)](https://docs.google.com/spreadsheets/d/10SEjCjKmFADro4TafX-Cs71iag5f3x5h/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #7 (March 18)](https://docs.google.com/spreadsheets/d/12jNRo0vUJhrLCtYx-Cp3GVuoy5eQnj9_/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #8 (March 25)](https://docs.google.com/spreadsheets/d/1oCOyVSoaOy6IIFQ0N59gAsq7IAWyOhfb/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)
- [Status Report #9 (April 1)](https://docs.google.com/spreadsheets/d/1KOl7L2LcLvWeqduLtsEsk4eO68WGsmZj/edit?usp=sharing&ouid=108559795662803254666&rtpof=true&sd=true)

## Deliverables 📎

- [Requirements Doc](https://docs.google.com/document/d/1C66FnCWDxnR_s_LJkmOPhhcgvqxIL_Nb4nIgPv4Jmf8/edit?usp=sharing)
- [PERT Chart](https://drive.google.com/file/d/1zxT65d9MiPaC1PnQvsr5o7Ux66FBWmNL/view?usp=share_link)
- [Gantt Chart](https://drive.google.com/file/d/1qh8im2stJEugzFQPf9ZiDdqd7fyUHf-S/view?usp=share_link)
- [Architecture and Design Document](https://docs.google.com/document/d/1AcekUm5w54v8Yck6m6VNviQgeEY7mYLrgksJJmyuAAw/edit?usp=sharing)
- [Test Plan](https://docs.google.com/document/d/1Qx8tzLzRq7-gU1-nO0IiQi3LQ2ugL1tOTzOjWcpyl5w/edit?usp=sharing)

## Org Chart
![NESOrgChart](https://user-images.githubusercontent.com/70494797/216732287-b8248b09-2edd-4a6f-bc0b-6b3dca0dfb67.jpeg)

## Roles and Responsibilities

### Project Manager

- Together with the chief architect, maintains a reasonable schedule to keep the project on track
- Decides project scope and acceptance criteria
- Delineates tasks between team members
- Records team's progress in weekly status reports

### Chief Architect

- Maintains a bird's eye view of the overall architecture
- Is the expert in general NES system behavior
- Informs the project manager on cost estimates for various tasks and engineer progress
- Assists in linking together disparate parts of the system
- Reports to Project Manager regarding project scope

### Engineer

- Gain knowledge in a specific area of NES hardware (CPU, PPU, I/O, ROM management, etc.)
- Divided among teams according to project needs
- Report to Chief Architect regarding functionality and integration

## Members

- Jake Hamzawi (HamSesh), Project Manager 
- Michael Norris (NotStanley4330), Chief Architect
- Jonah Bateman (Kahoot 3), Engineer
- Cameron Clark (Reason4Respawn), Engineer
- PJ Rape (ptrj96), Engineer
- Jacob Rawlings (Culker), Engineer