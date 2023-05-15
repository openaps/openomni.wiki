
# Openomni Wiki

Welcome to the openomni wiki! 
Here we describe how the Eros ("Classic") Omnipod and PDM communicate with each other. 
Because of the Pod is designed to be controlled by a single controller, we have to completely replace the PDM to use it for DIY closed loop.
Read further if you want to understand what has been learned about Omnipod for DIY use.

The original [test branch](https://github.com/LoopKit/Loop/tree/omnipod-testing) of Loop was released for public testing in April 2019
to use the Omnipod with Loop using a [Rileylink](https://getrileylink.org).
There have been several fixes, improvements, and releases since this testing branch was originally released for general use.
At this time for Loop Omnipod use,
it is recommended to use the [master branch](https://github.com/LoopKit/Loop/tree/master).

The Omnipod DASH uses all the same commands at the Message level as the Omnipod Eros,
but uses bundled Bluetooth messages (not described here) instead of RF packets for the transport.
Most modern DIY closed loop apps now support both Eros and DASH Omnipods.
Omnipod 5 is a variant of Omnipod DASH and is not described here. 

## PDM/Pod Communication Decode

We first started decoding with this Python [openomni RFcat reader](https://github.com/openaps/openomni/blob/master/openomni/bin/omni_listen_rfcat),
but when we needed extra data from the sub messages which were being send,
we switched to a more detailed C program running on Linux to sniff RF packets using a much cheaper RTLSDR dongle.

Run Linux or create a Virtual Machine with Linux using Virtualbox or Parallels and go to this repo to install the software: https://github.com/ps2/rtlomni.

For the previously used openomni setup you can follow the readme guide on OSX computers on the [main page](https://github.com/openaps/openomni)
or for a Windows machine this install guide: [[Alternate installation instructions for using RFcat]].

## Communications

* The protocol is described top-to-bottom in **[[Protocol|Protocol]]**.
* Communications between PDM and Pod are sent over **[[radio frequencies|RF-Modulation]]**.
* The lowest level of information exchange is
**[Packet Exchange](https://github.com/openaps/openomni/tree/master/analysis/packets)**.
* Packets are assembled into a specific **[[Message Structure|Message-Structure]]**.
* Messages to the Pod consist of one or more **[[Commands|Message-Types#Commands]]**. 
* Messages from the Pod consist of a single **[[Response|Message-Types#Responses]]**. 

## Implementations

1. [OmniKit RileyLink](https://github.com/LoopKit/OmniKit) Loop device driver for Eros
2. [AndroidAPS RileyLink](https://github.com/andyrozman/RileyLinkAAPS) Android device driver for Eros
3. [OpenAPS](https://github.com/openaps/oref0) GoLang device driver
4. [OmniBLE](https://github.com/LoopKit/OmniBLE) Loop device driver for DASH