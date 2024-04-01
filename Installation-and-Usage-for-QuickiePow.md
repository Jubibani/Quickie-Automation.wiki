
# Installation

> Automation for convenient Installation coming soon!
> 

<aside>
☝ requirements

- Install python
- set Execution Policy to Bypass
- Install Selenium Module
</aside>

## How to meet those requirements

- Installing python via Microsoft

![microsoft](https://github.com/Jubibani/Quickie-Automation/assets/125711731/b3a8e78b-ce3b-4ff1-8843-64be84ba30c1)

- set Execution Policy to Bypass
    
    *if error occur, just in case run this command:*
    
    ```powershell
    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
    ```
    
    The **`Set-ExecutionPolicy`** command in PowerShell is used to set the execution policy for PowerShell scripts on your system. The execution policy determines whether PowerShell scripts can be run and under what conditions.
    
    *if error persists, contact me in either of my socials being linked.* 
    
- Installing Selenium Module
    
    Open your `powershel.exe` and run this command
    
    ```powershell
    Install-Module Selenium
    ```
    

---

1. download the package
2. set up the selenium folder from the package, and then put it to `C: drive` 
    - copy the path and paste it to the source file `quickiePow.ps1`
    
    ![seleniumCpath](https://github.com/Jubibani/Quickie-Automation/assets/125711731/4be6cc20-f74c-49be-840b-307d6905ea21)

    *copy its `path` file*
    
    
    ![seleniumtoscriptpath](https://github.com/Jubibani/Quickie-Automation/assets/125711731/cbba2996-e6ed-4f28-9758-d2f51e2c7bab)

    
    *and then paste it to `quickiePow.ps1` selenium variable path.*
    
    ![seleniumpathscriptidentify](https://github.com/Jubibani/Quickie-Automation/assets/125711731/66ca2dcb-df74-4785-8401-86affcb76f29)


1. open the source file then fix the necessary paths
    
    in hindsight with copy pasting path file of `selenium` from `C: drive` to our `quickiePow.ps1` script file. we also need to do the same with our 3 files.
    
    > why you might ask? because each of our computer has different user profile paths.
    > 
    
    we have three files, correct?
    
    <aside>
    ☝ files
    
    - quickiePass.ps1
        - this is for logging in before automatically already logged in sites. If granted, it will access `quickieLog.vbs` .
    - quickieLog.vbs
        - When you logged in from `quickiePass` . the script proceeds to `vbs` file.
        - This is an abstraction or to hide the output of the running automation.
        - in order to know what script to hide. it directs to the initial script for quickie Automation which is the `quickiePow.ps1` script file.
    - quickiePow.ps1
        - all automation relies to this script.
    </aside>
    

now fix those files to your local path files. change these paths to your path.

### from `quickiePass.ps1`
![fromquickieps1](https://github.com/Jubibani/Quickie-Automation/assets/125711731/26788749-5aa9-4cb1-bcfd-c583b284cb4b)



- `$asciiArtFilePath`
    - This is for `the Rock.text` path file. change it to your local path in order for `quickiePass` to detect the ascii art.
- `-File 'C:.....'` path
    - after being granted within the if condition. it will direct to `quickieLog.vbs` . change it to your local path in order for `quickiePass` to detect and direct to `quickieLog.vbs`.

### from `quickieLog.vbs`
![quickieLog](https://github.com/Jubibani/Quickie-Automation/assets/125711731/ff8f1377-5533-45ab-ac26-a92298e2c94f)

```powershell
Set objShell = CreateObject("WScript.Shell")
objShell.Run "powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -File ""C:\Users\Jubibani\Desktop\LocalRepos\Automation\pow.scripts\QuickiePow\quickiePow.ps1""", 0, True
#change the C: path to your local path
```

### Make it clickable

1. Create a shortcut via `sent to desktop`
    ![send to desktop](https://github.com/Jubibani/Quickie-Automation/assets/125711731/ac360137-2493-4209-92ab-32ff3d964018)
    
    Optional: Change its logo.
    
    > properties> shortcut tab> change icon>browse> logo> select available custom logo.
    > 
2. set it to one click
    
    **navigate**
    
    > properties > Target
    > 
    
    
     ![target](https://github.com/Jubibani/Quickie-Automation/assets/125711731/30ef00b1-4a6e-4864-94fa-c9d6634d04dd)

   
    
    just before the file path of the target. enter this command:
    
    ```powershell
    powershell.exe -ExecutionPolicy Bypass -File
    ```
    
    it should look like
    
    ```powershell
    powershell.exe -ExecutionPolicy Bypass -File C: "the target path" 
    #the target path should not be touched as it has already been defined after creating the shortcut.
    #just add powershell.exe -ExecutionPolicy Bypass -File C: before the target path.
    ```
    
    The command **`powershell.exe -ExecutionPolicy Bypass -File`** is used to execute a PowerShell script file (**`-File`**) with the specified execution policy (**`-ExecutionPolicy`**). Here's what each part of the command does:
    
    - **`powershell.exe`**: This is the executable for running PowerShell scripts in a Windows environment. It launches a new instance of the PowerShell interpreter to execute the specified script file.
    - **`ExecutionPolicy Bypass`**: This parameter sets the execution policy for the PowerShell session. In this case, **`Bypass`** is being used, which allows scripts to run without any restrictions. Essentially, it bypasses the execution policy set on the system, allowing any script to be executed.
    - **`File`**: This parameter specifies that the subsequent argument is the path to a PowerShell script file that should be executed. The PowerShell interpreter will load and execute the script specified after this parameter.
    
    So, when you run this command, it launches a new PowerShell session with the execution policy set to **`Bypass`**, and then it executes the script file specified after the **`-File`** parameter, allowing the script to run without any restrictions imposed by the execution policy.
    

you should be able to run it now…

<aside>
☝ my contact is in my Github profile perhaps you need help

</aside>