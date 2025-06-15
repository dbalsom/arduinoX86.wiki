[PlatformIO](https://platformio.org/) is a development environment for microcontrollers.

# Installing PlatformIO

First, make sure you have [Visual Studio Code](https://code.visualstudio.com/) installed. 

PlatformIO has an excellent setup guide which you can access [here](https://docs.platformio.org/en/latest/integration/ide/vscode.html).

The jist of it though is you want to install the C/C++ extension:

![image](https://github.com/user-attachments/assets/695e91da-e003-4488-a0b9-da8bf1927a84)

then install the PlatformIO extension:

![image](https://github.com/user-attachments/assets/974e49f8-cdaf-407b-9b9c-bd0f1ea6b6a8)

You'll see a little ant-head on the left toolbar. Click it and PlatformIO will start installing itself.

![image](https://github.com/user-attachments/assets/ea6eaa85-0243-407b-a783-0f5cf11075e6)

Restart visual studio when you see this message.

![image](https://github.com/user-attachments/assets/02afcf68-b96c-42a9-b469-1acf88c667e8)

## Opening the ArduinoX86 project

In Visual Studio Code, go to File -> Open Folder.  Navigate to the `platformio/ArduinoX86` subdirectory of the repo.

## Selecting your Device

You'll next need to choose the correct environment for the board you have. Click the environment selector at the bottom of the window:

![image](https://github.com/user-attachments/assets/d34422cc-4875-4ba4-b8ec-09c9f672881a)

A panel will open at the top of the screen. Select `giga_r1_m7` for Arduino Giga, or `dueUSB` for the DUE.

![image](https://github.com/user-attachments/assets/85da2b12-a9e4-4bd0-8915-f21ee65a06bb)


