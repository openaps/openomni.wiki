Welcome to the openomni wiki!

## Installation of a radio frequency usb reader
You can follow the readme guide on OSX computers on the [main page](https://github.com/openaps/openomni). If you're using a windows machine, you can follow this install guide: [[Alternate installation instructions for using RFcat]]

## Communications

* The protocol is described top-to-bottom at **[Protocol](1.-Protocol)**.
* Communications between PDM and pod are sent over [radio frequencies](RF-Modulation).
* The lowest level of information exchange is [packet exchange](https://github.com/openaps/openomni/tree/master/packets).
* Packets are assembled into a specific **[message structure](2.-Message-Structure)**.
* We are currently working on understanding the different **[Message Types](3.-Message-Types)**.

***

## How to help

Please add pages containing packet captures, along with what you were doing to cause the packet exchange. For example, if it's a temp basal command, describe the % change and duration you selected in the UI, and then add your capture here:
 
**[Packet-Captures](4.-Packet-Captures)**