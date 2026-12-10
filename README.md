# EpicQuest steamless
<br>

Play **EpicQuest** without **Steam**!  
Gets an auth token without Steam and sends it to the game with a proxy  
The login script does **not** have the option to create an account, please make an account on another device or ask a friend. 
Note: you may be randomly logged out every few hours (idk the exact time) just click login again if the game is stuck in a loop  
This also works with [Goldberg](https://mr_goldberg.gitlab.io/goldberg_emulator/)  
## Requirements
Python 3.14 (3.15 may not work yet)  
python modules will be installed automatically 
## Quick start (gui)
Download repo (green code btn -> download zip)  
Extract zip  
Put the BepInEx plugin into EpicQuest's plugins folder (required on Linux)  
Run eqSteamlessGUI.pyw  
May take a few minutes to install packages  
login in the gui  
start proxy  
run game  
## How to use (command line)
**First time setup:**  
Download repo (green code btn -> download zip)  
Extract zip  
Put these files into EpicQuest game folder (replace existing files)  
Run login.py with python3 to generate auth token (do not share auth.txt!)  
<br>
**Play**  
You need Steam open unless using [Goldberg](https://mr_goldberg.gitlab.io/goldberg_emulator/).  
Start EpicQuest (RecRoom.exe)  
Wait for game to show login screen  
On Windows: run startAuthProxy.bat  
On Linux: run startAuthProxy.sh in terminal  
In game press F1 to reload the login screen (or any other way to reload it)  
<br>
On Linux it is important to run the sh script after the game reaches the login screen or else it won't be able to connect 
## Troubleshooting
I may add more onto this later  
**Error creating textual authentication agent (Linux)**  
Make sure you have pkexec installed and working  
Or just run sudo startAuthProxy.sh
## AI
Only part made with AI was LoginScreenReload because C# sucks  
Everything else is human slop  
## Links
[Mitmproxy](https://www.mitmproxy.org/)  
[Goldberg](https://mr_goldberg.gitlab.io/goldberg_emulator/)  
[EpicQuest](https://epicquest.app)  
[LoginScreenReload](https://github.com/Cart1416/RR-LoginScreenReload)  
