•	Windows 8.1 or newer, with appropriate environment variables set (details in the next step).

•	[MSYS2](https://msys2.org/).

•	A tool for UART communication, such as [Termite](https://compuphase.com/software_termite.htm).

•	[Eclipse IDE for Embedded C/C++ Developers](https://www.eclipse.org/).

•	[Software Development Kit for Ai-WB2 Series](https://drive.google.com/file/d/1CpdKCQ5eNje8mF5J-GvGqPW6yEQZwnUc).

If you have already met all requirements, feel free to skip the rest of these steps below.

## Setting Environment Variables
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