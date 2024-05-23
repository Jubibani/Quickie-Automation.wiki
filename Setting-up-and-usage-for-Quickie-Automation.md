# Creating A shortcut
I assume you have already read the Installation Page for Quickie Automation. Next up is setting it up for streamlined usage.

## Methods
Actually we can run quickie in two ways:
* Running the executable file from the dist folder
* using the powershell script file 

## Method 1: Using the Powershell script file
* Navigate to your `C:` drive where you placed the directory for Quickie Automation.
![image](https://github.com/Jubibani/Quickie-Automation/assets/125711731/09fb3a77-5727-4de6-80b7-8afc8e4406ba)

"C:\Quickie-Automation\pow.scripts\QuickiePow\user_login_or_register.ps1"
*  then locate the user_login_or_register file (pick the ps1)
![image](https://github.com/Jubibani/Quickie-Automation/assets/125711731/5adb15ac-1437-4802-a232-ada0b76d8dd7)

* Create a Shortcut and send it to Desktop
![image](https://github.com/Jubibani/Quickie-Automation/assets/125711731/5c11e9c3-4b9f-40df-bb7d-07168a23d958)


## then we set up the shortcut. 
Oh I know, it's so unprofessional but bear with it you nerd.

* in here we rename it to `Quickie`

* Change its Icon
> * change icon
> * browse...
> * and inside the Quickie Directory, find logo
> * pick logoAppIco

* set `powershell.exe -ExecutionPolicy Bypass -File <Quickie Shortcut file path>`
> * Locate the Target inside the properties
> 
![image](https://github.com/Jubibani/Quickie-Automation/assets/125711731/62a9f98e-302d-432b-96bb-7a0232703511)
> * add this command at the very first left of the target path:
> `powershell.exe -ExecutionPolicy Bypass -File <Quickie Shortcut file path>`
> * For example:
> `powershell.exe -ExecutionPolicy Bypass -File C:\Quickie-Automation\pow.scripts\QuickiePow\user_login_or_register.ps1`

## Hiding the Command prompt from the running script
* just add -windowstyle hidden within the command
* example: `powershell.exe -windowstyle hidden -ExecutionPolicy Bypass -File "C:\path\to\your\script.ps1"`

## Method 2: Running the executable file from the dist folder
Another way to do it is just locate the executable file of user_login_or_register.py inside the `dist` folder inside `Quickie Automation` directory.
* send to to Desktop
* then rename it to `Quickie`
