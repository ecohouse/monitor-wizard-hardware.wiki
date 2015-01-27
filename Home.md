Welcome to the monitor-wizard-hardware wiki! Details of the hardware will be documented in this wiki. The device firmware, "base station" software, and server-side software will be documented in separate repositories.

For full details, team members can see the design document (Google Drive - not public).

## What is the Monitor Wizard hardware?

Monitor Wizard is a design for low-power and low-cost wireless dataloggers, designed to sample data at regular intervals over the course of several months or years, and transmit that data wirelessly to a single "base station", where it can be stored or uploaded to the internet.  

## Overview

* nRF24L01 modules for transmission
* ATMega328p 
* Common sensors (humidity, light, temperature) on-board
* Interface to specialist external sensors