o	Let’s test one of Ai-WB2-12F’s main features: Wi-Fi connection. With Eclipse still open, go to `File -> New -> Makefile Project with Existing Code`, and choose `\wifi\station` in the `applications` folder.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/22442cb5-71d8-41df-9135-367e6143b886)

o	Unfortunately, build configurations must be set separately for each project. To save time, you can copy previous configurations from the blink project. Right click on the `station` project, then go to `Build Configuration -> Manage…`

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/1730e576-836e-4877-99cf-b7a414f97e2c)

o	In the `Manage Configurations` window, click `New…`

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/dc1caf24-a5f9-47da-b1e6-a12a6804a5f8)

o	Give the new configuration a name, then in `Copy settings from`, choose `Import from projects`, and choose `blink > Default` from the list.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/02807cc8-61d5-4d1f-ad75-1e17b7e466af)

o	Click `OK`, you will see the new configuration below `Default`. Select it and click on `Set Active`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/cebb09e1-935a-4f55-b5b4-032476865b17)

o	The `station` project now has the same build configurations as the blink project. You can double check that by going to Properties:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/d0ae6767-1e5a-4414-9038-99fa8c97bac1)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/cedfa96c-1447-41bd-b2de-a009ba737c32)

o	Next, we need to adjust a few things in the main code. Expand the project, then expand the `station` folder, and double click on `main.c`. Change `your ssid` to your nearest Wi-Fi SSID, and `your password` to that Wi-Fi’s password, or `""` if the Wi-Fi is open.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e3e1410b-1b7f-4931-95e5-3be2f85bb2d4)

o	Right click the project folder, and to save time, click `Build Project` directly, no need to click `Clean Project` first. Once again, wait for the right time to press EN on the Ai-WB2-12F module to download the code.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/d60d5d83-485c-4f7f-8723-60373fc312c9)

o	Open Termite and press EN again. If the provided SSID and password is correct, the final lines of the output will look like this:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a9d30c04-e738-4ee0-bbc1-236beee84d12)

o	Otherwise, if either information is incorrect, then it will infinitely attempt to reconnect every 2 seconds:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/12b4c36c-b062-444a-b183-f6fb113dd58e)

o	If you use your phone as a Wi-Fi hotspot, you will see the core chip’s info:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/adad98c1-6136-46a2-9c86-a34c6f66708f)