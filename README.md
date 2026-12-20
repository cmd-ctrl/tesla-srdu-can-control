# Tesla Model S Small Rear Drive Unit (SRDU) CAN Control

## Introduction

This project aims to control a Tesla Small Rear Drive Unit (SRDU) using CANbus messages only, without reflashing or modifying the OEM firmware. 

> [!WARNING]
> A few words of warning - I am running the motor on the bench. It can VERY EASILY generate torque, and hence wheel spin, without any throttle input and with the brake switch depressed (ie brake is on). 
> 
> It may well have other methods it can use you harm you that I don't know about. The project involves high voltage and potentially dangerous currents. I am not responsible for anything you do using the knowledge in this repo, and this has not been validated for use in a vehicle.

## Objectives

The point of all this was to see whether a Tesla SDU can be controlled by CANbus for use in an EV conversion. Various other means exist to control an SDU already. Aftermarket controllers by T2C and others will control several types of Tesla motor but will flash a firmware variant onto the Drive Inverter (DI), and will only flash one unit per purchase. 

The excellent Open Inverter community have followed a different approach and developed replacement hardware. These 'drop in' boards replace the OEM logic boards and allow for full open-source control of the motors.

My approach is to see if an SDU can keep its logic board and firmware but be controlled by CANbus and an inexpensive choice of hardware. Traditionally this has been very hard to do, since it is not (publicly at least) known what messages are needed. Different firmware versions are known to use or require different messages, to further complicate the issue. Plus the car itself is very verbose in terms of CAN messages and publicly available DBC files are often contradictory.

## Current Status

I have successfully run an unmodified Tesla Model S 85D Small Rear
Drive Unit on the bench using its original inverter control board
and original firmware.

So far I have demonstrated:

- Drive unit startup and enablement.
- Gear selection.
- Accelerator-controlled motor operation.
- Regenerative braking on accelerator release.
- Suppression of creep under specific experimental conditions.

The investigation is ongoing. Testing has so far been confined
to the bench.

## Hardware
On the motor side, the motor I have is from an S85D of unknown provenance. It is unmodified.

On the "controller" side, I am using an Arduino Due and an ISOLATED CANbus transceiver (I used a 3.3v one from SK Peng. Don't bother with a non-isolated one, it will give you pain). That Due's job is to send and receive a set of CANbus messages at precise timing intervals. You might be able to get a laptop to do that, but mine is too rubbish to be accurate enough. The laptop instead runs a Python program that has a number of functions: It uploads a message set to the Due, manages user input for gear selection, runs a bridge to post CAN traffic to vcan0 so I could run SavvyCAN at the same time, and provides responses to some of the DI traffic as needed.

## Firmware
The firmware is not hosted on this site. It is available for purchase along with other Tesla firmwares using a bit of Google. In my case, I am working with:

- Firmware version: 13-35-0
- Configuration ID: 33506
- Role: Rear Master
- Processor: TI TMS320C28x
- Vehicle: Model S 85D (non-performance, dual motor)

Version: DI_13-35-0_S-85D_Master_CFG-33506.hex

Eventually I will compile a catalogue of the different Model S variants and their CANbus catalogues but this will take me some time. 

## Reverse Engineering Methodology

The project would not be possible without heavy use of Codex and the work done by others (see Acknowledgements). The general process was as follows:

I took the control board out of the motor and ran it on the bench, with power and CANbus only, and recorded the output using SavvyCAN. This gave me a rough baseline of what the DI was outputting. The DI actually has three processors on it - what I call the DI, the 'main' processing brain (I think), the PM or 'Pedal Monitor' which, I think, monitors the pedal(s), and the FPGA which (I think) enforces gate dead time. I mostly looked at the DI.

I was able to work out what board variant I had from these messages.

I then purchased a firmware bundle and used the TM3Diag repo by Outlandnish. This incredible piece of work allowed me to unpack the firmware bundle and identify the hex files that my board were running.

I then downloaded Ghidra, which is some form of American Voodoo, and connected it to Codex. Codex wrote a bunch of MCP tools to connect to it, to save me manually trying to make sense of the decompilation and speed up things hugely. It looked at tools from the Bethington Ghidra repo and then wrote a bunch of its own. I loaded the DI firmware into it, having first segmented and byte-swapped it. See Outlandnish's Ghidra repo for tools for this.

I then fed the CANbus messages I saw from the DI into Codex, to get it to find the mailboxes set to transmit those messages and work its way back into the code base, to find out what they did. In reverse, I got Codex to look for receive mailboxes and the associated IDs that the DI consumed, and work out what they did.

Using hints from Outlandnish's code, I reconstructed the dbc files for the Model S to help further. I have created a specific one for the DI/PM combo I have.

After a huge amount of back and forth, I have now got a catalogue of CANmessages that will allow control of the motor.

## Immobiliser
The Model S SDU uses an immobiliser, and the key for it is needed to get the DI to work. Interestingly, it is stored on the DI itself, and requires that the car asks "is this the right key?" and that said key matches the stored key on the DI. Tesla themselves publish a routine in the firmware bundles that shows how to reset said key. I don't go into it here, but it is about 6 UDS messages and takes 15 mins by design. 

## Prerequisites

You need a Tesla throttle pedal. Others may work, not yet tested. 

You need either a Tesla brake switch or make up your own. It supplies 12V to either the brake 'on' or brake 'off' switch. More on brakes below. 

You need to ground the charging proximity pin, to tell the DI that it's not plugged into a charger. 

You need to supply HVIL. The DI wants to see c. 20mA across the plug pins. I used a 12V->5V buck converter with resistors in series for this.

The control board must be re-installed in the motor and the encoder reconnected.

## CAN Bus Messaging

In the CAN folder I supply the catalogue I used to make it run. A few things on this:

The immo key and challenge are not recorded here, but essentially when the DI is told that power is 'on' by CANbus, the DI asks the car to send the key. If the key is correct, the DI unlocks the immo. This happens once at startup.

Then, the cyclic message catalogue is sent. They are sent continuously, some with CRCs / checksums which need to be right.

Gear selection is done by 'requesting' a gear change, which the DI accepts or not, and then reports the gear selected. 

BE VERY CAREFUL with 'creep' - the DI can command torque with no accelerator input and with the brake switch on. The brake switch does NOT cause braking it seems. In the car, brake pressure is sent with another CAN message (more below). If you do not send brake pressure, creep will happen. If you do, you can prevent creep. My current setup sends a constant brake pressure. In future variants I will respond to brake switch status to send a spoofed brake pressure when needed.

Regen - regen seems to need motor speed to correlate correctly with wheel speed. Thus my Python script reads motor RPM and sends wheel speed to the DI. Using this, regen is enabled. I believe there are two settings (Standard and Low) but I haven't pinned that down yet.

## Experimental Results

Creep is disabled, motor will spin according to throttle input. Regen will slow motor to about 344 RPM, then leave it to freewheel down from there. The motor will spin with brake switch depressed but the DI will throw a 'both pedals pressed error'. Gear selection requires the correct sequencing (D->N->R etc)and brake switch must be depressed to change gear. These are still experimental results.

## Current Limitations

Currently, I am using an HV battery from an EV to allow for regen to happen. The DI performs a self check on powerup and needs at least 100V to pass this test. It has a min voltage threshold of 190V (I think), value recovered from firmware decompilation but I haven't tested it.

My control toolset for this is not ready for publication, and I can't promise it will be.

## Further Work

Plenty of further work! In no particular order:

Create a 'dashboard' controller. Simple http server between a Python script controlling the Due, and a webpage for display of motor speed, gear selected etc., and allow user to change gear, change regen settings and so on.

Improve and simplify the toolset.

Iterate the catalogue to reach a stable parameter set. I don't believe any new messages are needed; it's possible some could get stripped out.

Reverse engineer the other Model S Small Drive Unit firmwares I have to see if the message set changes. Goal here is to be able to select your variant, and have the correct catalogue. 

I will also be releasing the Ghidra MCP tools and methodology once I've cleaned it up


## Acknowledgements

- [Outlandnish – TM3Diag](https://github.com/outlandnish/tm3diag)
- [Outlandnish – Ghidra TMS320C28x](https://github.com/outlandnish/ghidra-tms320c28x)
- [Bethington – Ghidra MCP](https://github.com/bethington/ghidra-mcp)

## Disclaimer

I make no promises as to the accuracy of all this, it is a work in progress so use at your own risk. 

## Licence

This project is licensed under the [GNU General Public License](LICENSE), version 3 or any later version (GPL-3.0-or-later).
