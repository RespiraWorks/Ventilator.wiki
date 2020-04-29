With revisions from @martukas, I'm updating the "brain build" for devs to get up and running.

Buy:
- Linux SBC: https://www.mouser.com/ProductDetail/Raspberry-Pi/RPI4-MODBP-2GB-BULK?qs=%2Fha2pyFaduiq9oc0d1uK569Mu3%252BsSMVa9bhYkyZbjQ1oNl8pHrdrS2f8pDbixKgb
- uC Module: https://www.mouser.com/ProductDetail/STMicroelectronics/NUCLEO-L452RE?qs=sGAEpiMZZMtw0nEwywcFgEEYp888DlnM1Y5kGes2rJIHvcJjT1ZDkw%3D%3D
- 7" touchscreen: https://www.aliexpress.com/item/4000747984746.html
- uHDMI adapter (for Raspi 4): https://www.amazon.com/Seadream-Degree-Down-toward-Adapter-Connector/dp/B01EQC345A/
- mini USB cable: https://www.amazon.com/AmazonBasics-USB-2-0-Cable-Male/dp/B00NH13S44/
- jumper wires: https://www.amazon.com/GenBasic-Piece-Female-Jumper-Wires/dp/B01L5ULRUA/
- micro SD card: https://www.amazon.com/dp/B06XWMQ81P

Nice to haves
- Ethernet cable
- Powered USB hub
- Water (PSA: stay hydrated!)

Assembly
1. Mount raspi to screen.
2. Connect HDMI flex cable from screen to raspi. If using raspi4, use the adapter here.
3. Power screen from powered USB hub of wall power.
4. Power raspi 3b+/4 with microUSB/USB-C cable.
5. Connect raspi USB to 5V_TS microUSB on screen.
6. Connect mini USB to Nucleo and USB to your laptop, or raspi, if you're feeling frisky.
7. Jumper wire time.
    1. Raspi GPIO13 (pin 33) <--> Nucleo USART3-CTS (U10? the right one) (pin 28)
    2. Raspi GPIO12 (pin 32) <--> Nucleo USART3-RTS (U10? the right one) (pin 30)
    3. Raspi UART-TXD (pin 8) <--> Nucleo USART3-RX (U10? the right one) (pin 18)
    4. Raspi UART-RXD (pin 10) <--> Nucleo USART3-TX (U10? the right one) (pin 25)
8. Plug that micro SD card in.