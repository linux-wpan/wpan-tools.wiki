IEEE 802.15.4 has a mandatory feature for ACK's on L2 in a tight time frame. ACKs are only needed for data and command frames and not beacon or ack frames. Many transceiver implement this ACK handling as automated task in the hardware which can be enabled.



Transceivers **with** hardware support for ACK handling:
* at86rf212
* at86rf212b
* at86rf230
* at86rf231
* at86rf232
* at86rf233
* atusb (at86rf231 + mcu)
* cc2420
* cc2520
* cc2531 (cc2520 + mcu)
* mrf24j40
* adf7242
* Xbee

Transceivers **without** hardware support for ACK handling: