**Do you have problems or doubts? Check this article to see if your question is listed here!**

## What does WLE stands for? 😕 
We gave the name BastWAN-WLE because the microcontroller on the boards is based on STM32WLE5CCU6, you can see that has a WLE on the name, which also is to differentiate the board from its sister the BastWAN board.

## My board has a "DevEUI" printed on the chip's sticker, I have to use this one? 🔑 
Each board has a different and unique DevEUI printed on a sticker that is on top of RAK's chip, this is assigned by the manufactured (RAK). This number is necessary to identify the device that is joining into LoRaWAN applications, however, you can generate a new one and use it in your code to join the application. We recommend you use the one printed on the sticker. The `DevEUI` format is Hex format and MSB first.

## When I upload a code to my board several warnings appear in the console. ⚠️ 
This is normal behavior since the computer is communicating to the RAK's chip, once the communication is done you must see a message showing that the code has been uploaded successfully.

## The information received in the LoRaWAN application only shows random characters. 💱 
LoRaWAN communication needs a PayLoad to decode the received data. That is the reason you only see random characters in the received data.

## I need to add a battery, What type of battery I can plug in my BastWAN-WLE? 🔋

BastWAB-WLE has a battery charger that provides 4.2v to charge a battery and a regulator that manages the battery voltage output to 3.3v which is the operating voltage for the BastWAN-WLE, supporting Li-Ion and Li-Po batteries. So a LiPo or LiIon 3.7v battery is what you need.


## My question is not here! 😶‍🌫️
You can always contact our Support Team by sending us a request on our [Contact Us](https://electroniccats.com/contact/) page.