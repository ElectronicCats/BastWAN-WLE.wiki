# Install Arduino IDE

## Download Arduino IDE
The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions, and a series of menus. It connects to different boards’ hardware to upload programs and communicate with them.

You need to download and install Arduino IDE you can find it [here](https://www.arduino.cc/en/software) for different O.S.

![Arduino](https://upload.wikimedia.org/wikipedia/commons/8/87/Arduino_Logo.svg)

After installing Arduino IDE you will see the next window.

![duino1](https://user-images.githubusercontent.com/107638696/196268684-8a17275d-c003-4a36-beda-088bacbd9d55.png)

## Install RAK Core using Boards Manager

After you have the Arduino IDE, you will have to install RAK 3172's core , 
don't worry it is nothing to write home about, here is a quick guide on how to install them:

To add board support for our products, start Arduino IDE and open the Preferences window (**File** > **Preferences**).

![duino2](https://user-images.githubusercontent.com/107638696/196268726-39d4f20d-a64a-4c3a-a2af-27af12b7f429.png)

Now copy and paste the following URL into the 'Additional Boards Manager URLs' input field:

                https://raw.githubusercontent.com/RAKWireless/RAKwireless-Arduino-BSP-Index/main/package_rakwireless.com_rui_index.json

![duino3](https://user-images.githubusercontent.com/107638696/196268812-4105de49-7add-4d2e-94a3-fd252fbdfa02.png)

- If there is already an URL from another manufacturer in that field, click the button at the right end of the field. This will open an editing window allowing you to paste the above URL onto a new line.
- Press the "OK" button.
- Open the "Boards Manager" that is in **Tools>Board>Boards Manager**.
- Now write "RAKwireless RUI STM32 Boards" (without quotes) in the search bar.
- Click in install, just wait to finish installing, and only close the window. 

![duino4](https://user-images.githubusercontent.com/107638696/196269847-fcccf476-fa0a-4208-810a-ceeedf4412b8.png)

- In **Tools>Boards**, scroll down in the boards' list you can see the RAKwireless RUI STM32 Boards.

![duino5](https://user-images.githubusercontent.com/107638696/196270168-bc32f3e6-2c5d-4c19-a300-259539f6d57a.png)

This board is recognized as a WisDuo RAK3172 Evaluatuation Board.

![duino7](https://user-images.githubusercontent.com/107638696/196271399-e7ad7661-d3d0-4457-ac81-6f974238dd93.png)

## Install RAK WisBlock RUI library

Once you installed the RAKwireless RUI STM32 Borads core you will have directly the examples without the need of installing it from the Libraries manager.

You can find the examples in **File>Examples> RAK WisBlock RUI examples**

![duino6](https://user-images.githubusercontent.com/107638696/196272121-dffe9322-fd40-4afa-89f8-4974d8b570e6.png)
