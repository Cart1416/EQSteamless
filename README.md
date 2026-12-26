# EpicQuest steamless

Play **EpicQuest** without **Steam**!  
The login script does **not** have the option to create an account, please make an account on another device or ask a friend.  
This also works with [Goldberg](https://mr_goldberg.gitlab.io/goldberg_emulator/)  
## Requirements
[Python](https://www.python.org/downloads/release/python-31411/) 3.14 (3.15 may not work yet)  
python modules will be installed automatically 
## Quick start (gui)
[Download repo](https://github.com/Cart1416/EQSteamless/archive/refs/heads/main.zip) (green code btn -> download zip)  
Extract zip  
Put the BepInEx plugin into EpicQuest's plugins folder (required on Linux)  
Run eqSteamlessGUI.pyw  
May take a few minutes to install packages  
login in the gui  
start proxy  
run game  
<details>
<summary>Command line instructions</summary>  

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
</details>

## Troubleshooting
I may add more onto this later  
**Error creating textual authentication agent (Linux)**  
Make sure you have pkexec installed and working  
Or just run sudo startAuthProxy.sh  


**Game inf loading**  
You may be randomly logged out every few hours (idk the exact time) just click login again if the game is stuck in a loop  
## How it works
Gets an auth token without Steam and sends it to the game with a proxy  
## AI
Only part made with AI was LoginScreenReload because C# sucks  
Everything else is human slop  
## Links
[Mitmproxy](https://www.mitmproxy.org/)  
[Goldberg](https://mr_goldberg.gitlab.io/goldberg_emulator/)  
[EpicQuest](https://epicquest.app)  
[LoginScreenReload](https://github.com/Cart1416/RR-LoginScreenReload)  
## Note
This project is not affiliated with or endorsed by EpicQuest  
I am not responsible for what you do with this 
