•	Windows 8.1 or newer, with appropriate environment variables set (details in the next step).

•	[MSYS2](https://msys2.org/).

•	A tool for UART communication, such as [Termite](https://compuphase.com/software_termite.htm).

•	[Eclipse IDE for Embedded C/C++ Developers](https://www.eclipse.org/).

•	[Software Development Kit for Ai-WB2 Series](https://drive.google.com/file/d/1CpdKCQ5eNje8mF5J-GvGqPW6yEQZwnUc).

If you have already met all requirements, feel free to skip the rest of these steps below.

# Setting Environment Variables
o	Press Win + R, in the text box type `control panel`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/edb83f19-11c5-4d52-be9d-f000c55f0913)

o	Type `env` in the search box, and choose `Edit the system environment variables`. Click `Yes` if a prompt screen appears. The `System Properties` window will open after that, click `Environment variables…` at the bottom.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/6b6c278e-abe8-4a20-9cf3-c52fbfd31b01)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e9f703e6-a97a-434c-86c3-b99542318976)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/b498ad3c-e97a-4be4-9f70-78b8623dba92)

o	You can see two regions, `User variables for {your computer username}`, and `System variables`. On `User variables` field, click `New…`, then type `MSYS2_PATH_TYPE` for `Variable name`, and `inherit` for `Variable value`. Click `OK` when done.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a30eb316-bbbc-4324-9ca5-13aa224403b5)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e1b5d468-05c9-46e5-aab3-17f53e0810c1)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/2c60ddc1-5db5-4fe2-8a01-bae01a07ea45)

o	Next, on `System variables`, choose `Path`, and click `Edit…`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/22f5fc9f-fccb-4412-81d1-5e23853e2e91)

o	Click `New`, then `Browse…`, and select the `\toolchain\riscv\MSYS\bin` folder from the downloaded SDK. Then click `OK` to save the directory, and `OK` again to go back to the environment variables window.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/c06defe7-d333-4414-95fb-6bc299f9bf2f)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e9d6846c-c59b-4a32-8504-80cc4076b444)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/0ddb9c15-e861-4736-a130-88206c83dee0)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/db47e413-80c1-4d9d-b87c-cb5dd89dd9bc)

o	Double check the newly added user variable and system path. When done, click `OK` two more times to save all changes and close the `Environment Variables` and `System Properties` window.

# Installing MSYS2 and make
o	Go to https://msys2.org/. Scroll down and click the download link under Installation section.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/9d9d19ae-1183-4833-9769-b4c1b5022720)

o	Wait for the download to finish, then run the installation.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/38007ac4-83db-4321-a7bc-795b1908ae7e)

o	Click `Next`. Specify where MSYS2 will be installed, default is `C:\msys64`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a42d7f57-5a56-4b4a-b3f0-18728bba15f8)

o	`Next`. Leave this part unchanged.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e6022e76-57ec-44ae-85b0-01dc0d880838)

o	`Next`. Wait for installation to complete.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/f4317ed5-3814-43f3-8cfb-ef14cc9b9501)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/cf7b9e8f-de35-4b35-a89c-55954edc5a29)

o	`Next`. Leave the checkbox checked, and click `Finish` to launch MSYS2.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/fd88ee32-a338-4bc8-af8a-708dec2aba63)

o	A black terminal window will appear:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/41e78d90-6ea9-408b-ae77-49c33a244d97)

o	Inside the terminal, type `pacman -S make`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/43fc7f0e-46e1-4b48-ae7c-a79b4d88cf9d)

o	Press Enter, then type `y` and Enter again when prompted:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/5eed2baf-14ee-4196-ab3f-57cacdac18ad)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a30c269b-95a1-4b88-be0a-662649076d9f)

o	You have successfully installed `make`. You may close this window now.

# Installing Termite
There are many programs that can transmit and receive UART signals. In this tutorial, we will take a look at Termite, a Serial terminal by CompuPhase.
o	Go to https://compuphase.com/software_termite.htm, then scroll down and click on the download link under `Downloads & license`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/1df13efe-d793-490e-bc61-496580e2aaf8)

o	Wait for the download to finish, then run the installation.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/762ed937-704f-4d4f-a084-6c4c672f6433)

o	`Next`, shows the list of features that will be installed. Check/uncheck the features you want/don’t want.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/482118f6-91cf-448f-b47b-b9074ee196a7)

o	`Next`, choose an install location, default is `C:\Program Files (x86)\Termite`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/90a96a3c-187e-47a6-9a6c-d7778595c291)

o	Click `Install`, and wait for installation to complete.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/7836df08-4e05-4364-9e8e-1773549dba10)

o	Leave `Run Termite` checkbox checked, _**but do not click Finish**_ yet. Instead, **_plug in your Ai-WB2-12F module now_**. If this is the first time you connect the module to your computer, you will get this notification:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/99915b34-d558-4458-ad3c-59379f858f5f)

o	Wait for about a minute, then go to `Control Panel` again, find and open `Device Manager`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/32aa89c6-012c-497f-ae7e-45a0e6ca1826)

o	In the list of drivers, find `Port (COM & LPT)`, expand it, you will see `USB-SERIAL CH340 (COMx)`, where `x` is a number assigned by your computer. Note down this `COMx`, which will be used quite often later.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/d8781862-fa28-4b6f-b9f6-c2769acc1c10)

o	You can now click `Finish` on the Termite installation window. Termite will be launched shortly.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/c39f438d-9185-42ee-bd88-0d5fa7c86fb2)

o	Click `Settings`, then change the following:

* 	`Port` to the previously noted `COMx`.

* 	`Baud rate` to `115200`, Ai-WB2-12F’s default.

* 	`Transmitted text` to `Append CR-LF`, for future convenience.

* 	`Polling` to `1` ms. Not required, but the faster, the better.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e0be2fd9-0132-4a84-b531-997821399b13)

o	Double check everything, and click `OK`. Termite should be initialized and ready now, with `COMx` and baud rate displayed at the top left corner.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e709d1e8-3f7d-4c08-a2c5-cd0426c2273c)

# Installing Eclipse
o	Go to https://eclipse.org/, and download the installer.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/3ebe2500-e36b-4cf3-ba16-7ecd18b13200)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/874b3cbf-113c-4a70-87d6-b001f6298aa9)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/483e7b17-f739-4a8e-b60b-3de473fd4e29)

o	Run the installer. Scroll down and choose `Eclipse IDE for Embedded C/C++ Developers`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/f0d558f3-c23b-4349-b62a-81ca939f6c50)

o	Choose an `Installation Folder`. For `Java 17+ VM`, any version is fine. I personally prefer the latest version.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/693f3d0d-179d-4bcd-8ee5-8ccdb0b5f9ae)

o	Click `Install`, then click `Accept Now` when the User Agreement window appears. Wait for installation to finish.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/41b0fcf3-fb9b-428e-9fff-616e7d397ac0)

o	Installation complete. Click `Launch` to run Eclipse right away. The Launcher window will appear.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/42f4eed7-852f-4640-9c1d-3d5db9f9ae74)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/14bd1e31-9de9-4717-bc77-64a26665a387)

o	Choose a workspace directory, default is `C:\Users\{your_computer_username}\eclipse-workspace`. Then click `Launch`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/8336b6e2-e15b-4aad-8504-631653cb1f30)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/54a13216-bdec-4311-90cc-4b9e79197b7f)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/ac37961c-fa9b-4135-ba17-7cc35328ff49)

o	After closing the Welcome screen, this will be your main work area:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/84840e45-ab5d-4cca-b207-f9153fa56ea2)

o	We need to set up a few more things to get Eclipse ready. Go to `Window -> Preferences`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/616e0009-cb48-4b3f-bbe5-fadccb3f5395):

o	Under `MCU`, go to `Global Build Tools Path`. In `Build tools` folder, select `\msys64\usr\bin` from where you installed MSYS2 earlier.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/7c7248da-e526-4c29-9a24-c660ed533555)

o	Also under `MCU`, go to `Global RISC-V Toolchains Paths`. In `Toolchain folder`, select `{SDK_location}\toolchain\riscv\MSYS`, and click `Apply and Close`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/6366081d-516d-4116-bfdf-8d519d3ebb83)

This wraps up our initial setup for Eclipse. You are now ready to create your very first project!