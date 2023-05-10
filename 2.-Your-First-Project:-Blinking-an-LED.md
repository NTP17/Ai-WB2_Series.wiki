o	Go to `File -> New -> Makefile Project with Existing Code`:

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/a322b661-2b61-44a7-a78a-5be44de732b4)

Alternatively, just click `Create a new Makefile project in a directory containing existing code` at the top left corner. Either way will open the same New Project window.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/c63f7b03-b9b3-4647-88f7-ea410312a9e6)

o	On the New Project window, set `Existing Code Location` to `{where you saved the SDK}\Ai-Thinker-WB2\applications\get-started\blink`. Then give your project a name, and set `Toolchain for Indexer Settings` to `RISC-V Cross GCC`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/ab9b8503-96dd-44d8-8d23-1d967aee0c8d)

o	Click `Finish`. You will see the project folder being created to the left. You may see a few errors and warnings under `Problems`, which you can safely ignore for now.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/1aacefdb-2d7d-4088-a8f7-4239588ffccd)

o	Right click the project folder, and click `Properties` (or simply select the folder and press Alt + Enter).

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/62ddadd6-f46e-4f22-963d-42ada5dd0dbf)

o	Click on `C/C++ Build`. Under `Builder Settings`, uncheck `Use default build command`, and type `make` in Build command. Under `Behavior`, empty the `Clean` textbox, and change `Build (Incremental build)` to `flash p=COMx`. After clicking `Apply and Close`, `Clean Project` will compile the project, and `Build Project` will _**both**_ compile the project _**and**_ download it to your Ai-WB2-12F.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/0b4575ec-a6ca-4c4e-99aa-fc3d058a9115)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/59c2530a-2778-40dd-8348-03ff4cc28b30)

o	Right click the project folder again, and click `Clean Project`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/041548bf-a203-4739-bf92-0a3ec7b3bbb0)

o	Since this is the first time you compile the project, it will take around 6 to 8 minutes to finish. You can observe the progress in the Console at the bottom.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/1db7dbfc-fa33-4dc4-ab3d-20a5243a4cfe)

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/8220e1a2-eb00-4d69-9f04-81f375707c95)

o	You have successfully compiled your first project. To actually see this project in action on your Ai-WB2-12F module, right click on the project folder, and click `Build Project`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/2aa5f272-cf00-489c-8ccd-3186a07345c6)

o	Since you have already compiled the project once, the progress is now much faster, only taking a few seconds.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/4ca3f031-b4af-4a18-9953-dc0a1f987a3e)

o	Put your hand on the EN button on the module, and press it as soon as the console outputs `Please Press Reset Key!` (See picture below).

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/94a53811-a4c0-4cc2-b0eb-2a9c5de25520)

o	Wait for a few more seconds. When the console output is the same as below, you have successfully downloaded the project to your Ai-WB2-12F module.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/e6b5e237-6092-4f5e-85c0-07c3ac9e4a53)

o	However, you will not see the code immediately in action yet. Remember Termite? Open it now, and press EN again. On your Ai-WB2-12F, you will see a blue LED blinking on and off every second, and on Termite, you will see a bunch of green text like below. Every time the blue LED turns on, the module will also put `Turning the LED ON!` on the Termite screen, then `Turning the LED OFF!` when the blue LED turns off.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/9b5e0a8f-ffe3-4ba8-b8f7-07d978de9dd4)

Congratulation, you have successfully run your very first project on the **_Ai-WB2-12F_** by Ai-Thinker! If you are curious about the code, you can expand the project folder, then expand the blink folder inside. The main code will be in `main.c`.

![image](https://github.com/NTP17/Ai-WB2_Series/assets/108677525/16660fa0-1ee0-43ad-b848-6002a5411307)
