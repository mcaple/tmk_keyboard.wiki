https://en.wikipedia.org/wiki/HIL_bus

http://bitsavers.informatik.uni-stuttgart.de/pdf/hp/hp-hil/45918A-90001_HP-HIL_Technical_Reference_Manual_Jan86.pdf

# HIL Keyboards


# SDL receptacle
two types of SDL receptacles are used in the HP-HIL
system: II A" and liE" keying configurations.
To identify the keying of a receptacle, two methods are used. First, the
receptacles usually will have an "A" or liE" visible on the outside back or
on the inside back (difficult to see when present). Second, the "A"
keyed receptacles are now molded in white plastic, while the liE" keyed
receptacles are black. 

The HP part numbers for the SOL receptacles are as follows:

    "A" Keying, White, Female SDL: AMP PIN 1-520192-1
    "E" Keying, Black, Female SDL: AMP PIN 5-520791-1 


# Interconnection Cable
The pinouts and connections of HP-HIL cables are shown in Figure 2-4. As with
the receptacles, the plugs are molded in colors to denote keying. Clear plugs
are "All keyed, and correspond to white receptacles. Smoke colored plugs are IIE"
keyed and correspond to black receptacles. 

![](https://i.imgur.com/lL8td6A.png)

https://en.wikipedia.org/wiki/Shielded_data_link_connector






# Frame
![](https://i.imgur.com/31v42AM.png)



# HIL Commands
p.4-2

|Opcode|Mnemonic|Description|
|-|-|-|
|00h|IFC|Interface Clear|
|01h|EPT|Enter Pass-ThruMode|
|02h|ELB|Enter Loop-Back Mode|
|03h|IDD|Identify and Describe|
|04h|DSR|Device Soft Reset|
|05h|PST|Perform Self Test|
|06h|RRG|Read Register|
|07h|WRG|Write Register|
|08 .. 0Fh|ACF|Auto Configure|
|10 .. 1Fh|POL|Poll|
|20 .. 2Fh|RPL|RePoll|
|30h|RNM|Report Name|
|31h|RST|Report Status|
|32h|EXD|Extended Describe|
|33h|RSC|Report Security Code|
|34 .. 3Ch||RESERVED FOR FUTURE USE|
|3Dh|DKA|Disable Keyswitch AutoRepeat|
|3Eh|EKl|Enable Keyswitch AutoRepeat, cursor key repeat rate = 1/30 second *|
|3Fh|EK2|Enable Keyswitch AutoRepeat, cursor key repeat rate = 1/60 second *|
|40 .. 46h|PR1 .. PR7|Prompt 1 •. Prompt 7|
|47h|PRM|Prompt (General Purpose)|
|48 .. 4Eh|AK1 .. AK7|Acknowledge 1 .. Acknowledge 7|
|4Fh|ACK|Acknowledge (General Purpose)|
|50 .. 7Fh||RESERVED FOR FUTURE USE|
|80 .. EFh||Device-Specific Commands|
|F0 .. F9h||RESERVED FOR FUTURE USE|
 