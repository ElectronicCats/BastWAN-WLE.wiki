**Do you have problems or doubts? Check this article to see if your question is listed here!**

## What does WLE stands for? 😕 
We gave the name BastWAN-WLE because the microcontroller on the boards is based on STM32WLE5CCU6, you can see that has a WLE on the name, which also is to differentiate the board from its sister the BastWAN board.

## My board has a "DevEUI" printed on the chip's sticker, I have to use this one? 🔑 
Each board has a different and unique DevEUI printed on a sticker that is on top of RAK's chip, this is assigned by the manufactured (RAK). This number is necessary to identify the device that is joining into LoRaWAN applications, however, you can generate a new one and use it in your code to join the application. We recommend you use the one printed on the sticker. The `DevEUI` format is MSB first.

## When I upload a code to my board several warnings appear in the console. ⚠️ 
This is normal behavior since the computer is communicating to the RAK's chip, once the communication is done you must see a message showing that the code has been uploaded successfully.

## The information received in the LoRaWAN application only shows random characters. 💱 
This core and library use CayenneLPP for uplink payload format, so modify your application to decrypt the information using CayenneLPP and you should be watching the correct information.

## My question is not here! 😶‍🌫️
You can always contact our Support Team by sending us a request on our [Contact Us](https://electroniccats.com/contact/) page