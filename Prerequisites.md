•	Windows 8.1 or newer, with appropriate environment variables set (details in the next step).

•	[MSYS2](https://msys2.org/).

•	A tool for UART communication, such as [Termite](https://compuphase.com/software_termite.htm).

•	[Eclipse IDE for Embedded C/C++ Developers](https://www.eclipse.org/).

•	[Software Development Kit for Ai-WB2 Series](https://drive.google.com/file/d/1CpdKCQ5eNje8mF5J-GvGqPW6yEQZwnUc).

If you have already met all requirements, feel free to skip the rest of these steps below.

# Setting Environment Variables
o	Press Win + R, in the text box type _control panel_:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/edb83f19-11c5-4d52-be9d-f000c55f0913)

o	Type _env_ in the search box, and choose _Edit the system environment variables_. Click _Yes_ if a prompt screen appears. The _System Properties_ window will open after that, click _Environment variables…_ at the bottom.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/6b6c278e-abe8-4a20-9cf3-c52fbfd31b01)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e9f703e6-a97a-434c-86c3-b99542318976)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/b498ad3c-e97a-4be4-9f70-78b8623dba92)

o	You can see two regions, _User variables for {your computer username}_, and _System variables_. On _User variables_ field, click _New…_, then type **MSYS2_PATH_TYPE** for _Variable name_, and **inherit** for _Variable value_. Click _OK_ when done.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a30eb316-bbbc-4324-9ca5-13aa224403b5)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e1b5d468-05c9-46e5-aab3-17f53e0810c1)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/2c60ddc1-5db5-4fe2-8a01-bae01a07ea45)

o	Next, on _System variables_, choose _Path_, and click _Edit…_:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/22f5fc9f-fccb-4412-81d1-5e23853e2e91)

o	Click _New_, then _Browse…_, and select the _\toolchain\riscv\MSYS\bin_ folder from the downloaded SDK. Then click _OK_ to save the directory, and _OK_ again to go back to the environment variables window.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/c06defe7-d333-4414-95fb-6bc299f9bf2f)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e9d6846c-c59b-4a32-8504-80cc4076b444)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/0ddb9c15-e861-4736-a130-88206c83dee0)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/db47e413-80c1-4d9d-b87c-cb5dd89dd9bc)

o	Double check the newly added user variable and system path. When done, click _OK_ two more times to save all changes and close the _Environment Variables_ and _System Properties_ window.

# Installing MSYS2 and make
o	Go to https://msys2.org/. Scroll down and click the download link under Installation section.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/9d9d19ae-1183-4833-9769-b4c1b5022720)

o	Wait for the download to finish, then run the installation.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/38007ac4-83db-4321-a7bc-795b1908ae7e)

o	Click _Next_. Specify where MSYS2 will be installed, default is _C:\msys64_.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a42d7f57-5a56-4b4a-b3f0-18728bba15f8)

o	_Next_. Leave this part unchanged.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e6022e76-57ec-44ae-85b0-01dc0d880838)

o	_Next_. Wait for installation to complete.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/f4317ed5-3814-43f3-8cfb-ef14cc9b9501)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/cf7b9e8f-de35-4b35-a89c-55954edc5a29)

o	_Next_. Leave the checkbox checked, and click _Finish_ to launch MSYS2.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/fd88ee32-a338-4bc8-af8a-708dec2aba63)

o	A black terminal window will appear:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/41e78d90-6ea9-408b-ae77-49c33a244d97)

o	Inside the terminal, type **pacman -S make**:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/43fc7f0e-46e1-4b48-ae7c-a79b4d88cf9d)

o	Press Enter, then type **y** and Enter again when prompted:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/5eed2baf-14ee-4196-ab3f-57cacdac18ad)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a30c269b-95a1-4b88-be0a-662649076d9f)

o	You have successfully installed make. You may close this window now.