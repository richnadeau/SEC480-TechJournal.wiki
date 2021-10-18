# Milestone 6 - 480utils.ps1 Script

## Installing + Confinguring Visual Studio Code onto xUbuntu

In a terminal on xUbuntu, install Visual Studio Code via snap:

`sudo snap install --classic code`

After it finishes installing we will go and integrate visual studio code with our Github Repo. Open the app and go to Source Control on the left panel and then hit "clone repository". You will then be able to put in the link to your GitHub and clone your repository there. You can put your repository anywhere on your machine, I put mine in documents. When prompted hit the check off and hit the button that says you trust the authors. After this your screen should look something like this:

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VSCODE/VSCODESS1.PNG?raw=true)

Next we will install the PowerShell extension for VScode. Go to the extensions tab on the left pane of VScode app, search "powershell" into the extension search, then powershell should be the first thing that comes up.

![](https://github.com/richnadeau/SEC480-TechJournal/blob/main/Screenshots/VSCODE/VSCODESS2.PNG?raw=true)

Click "Install" to install the extension and it should install. Now you can create .ps1 scripts and push them to your GitHub Repository!

[Here](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.ps1) is where you can find my PowerShell script that I created for making Linked/Full Clones from SnapShots in my vCenter environment. [Here](https://github.com/richnadeau/SEC480-TechJournal/blob/main/480-utils/480-utils.json) is where you can find my default JSON file.