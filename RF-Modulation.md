
* 433.923MHz center signal
* [2-FSK](https://en.wikipedia.org/wiki/Frequency-shift_keying), with 26.37kHz deviation
* 40625bps data rate (before manchester)
* [Manchester](https://en.wikipedia.org/wiki/Manchester_code) coded, non-ieee
* SYNCM_CARRIER_16_of_16 (16/16 sync word bits detected)
* MFMCFG1_NUM_PREAMBLE_8 (8 bytes of preamble)
* Sync word: 0x54c3
* 8-bit crc with standard/common polynomal

#### RF HARDWARE used to RECEIVE transmissions from PDM or Pod

For SDR capture, you can use one of the following devices, or any SDR capable of capturing 2048000 samples per second at the 433.90MHz rf range. You'll need software to demodulate this data (see below):
  * [rtl-sdr usb dongle](https://www.amazon.com/gp/product/B00P2UOU72) 
  * [HackRF One](https://greatscottgadgets.com/hackrf/)

For hardware based demodulation, you can use a cc111x based device like one of these:
  * [RFCat](http://int3.cc/products/rfcat)
  * [TI USB Stick](http://www.ti.com/tool/cc1111emk868-915)
  * [RileyLink](https://github.com/ps2/rileylink)

#### SOFTWARE for capturing/decoding SDR signals
  * [SDR#](http://www.rtl-sdr.com/tag/sdrsharp) - to capture sdr iq data
  * [omnipod_decode](https://github.com/ps2/omnipod_rf) This code will extract packets of correct length from raw sdr iq data, and will verify CRCs.
  * [baudline](http://www.baudline.com/) will show signal characteristics

#### SOFTWARE for doing hardware based demodulation:

  * [rfcat](https://bitbucket.org/atlas0fd00m/rfcat)
  * [omni.py](https://github.com/openaps/openomni/blob/master/rfcat/omni.py) - tool to explore omnipod signals with rfcat
  * [SmartRF Studio](http://www.ti.com/tool/smartrftm-studio) and an [omnipod configuration](https://github.com/ps2/omnipod_decode/blob/master/cc1110_24mhz.xml) for it.
  


