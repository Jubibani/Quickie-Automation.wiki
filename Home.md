# Automations vs scripts vs Automation scripts

1. **`Automation`:**
    - **Definition:** Automation is the use of technology, software, or systems to perform tasks or processes without human intervention. The goal is to increase efficiency, reduce manual effort, and minimize errors by allowing machines to handle repetitive or routine activities.
2. **`Script`:**
    - **Definition:** A script is a set of instructions written in a scripting or programming language that is executed by a computer. Scripts are used to automate tasks, perform calculations, manipulate data, or carry out specific operations. They can be short and simple or long and complex, depending on the task at hand.
        
        <aside>
        💡 Have you heard about `batch script`? what is the difference with `python script`?
        
        # `Batch Script` vs `Python Script`
        
        1. **Scripting Language:**
            - **Batch Scripts:** Batch scripts are typically written using the Windows Batch Scripting language, which is a simple scripting language integrated into the Windows operating system. Batch files have the extension ".bat" or ".cmd."
            - **Python Automation Scripts:** Python is a general-purpose programming language widely used for automation. Python scripts are more versatile and can be used across different platforms (Windows, Linux, macOS).
        2. **Platform Compatibility:**
            - **Batch Scripts:** Primarily designed for Windows systems. While some commands may work on other platforms with the help of compatibility layers (like Cygwin), batch scripts are not inherently cross-platform.
            - **Python Automation Scripts:** Python is inherently cross-platform. Python scripts can be run on Windows, Linux, macOS, and other operating systems without modification, making them more versatile in heterogeneous environments.
        3. **Syntax and Capabilities:**
            - **Batch Scripts:** Limited in terms of syntax and capabilities. Batch scripting is suitable for basic file manipulation, executing commands, and simple logic.
            - **Python Automation Scripts:** Python offers a more extensive set of libraries and modules, making it suitable for a wide range of automation tasks. Python has a clean and readable syntax, which makes it easier to learn and maintain.
        4. **Community and Ecosystem:**
            - **Batch Scripts:** The Windows Batch Scripting community is smaller compared to the Python community. There are fewer third-party libraries and resources available for batch scripting.
            - **Python Automation Scripts:** Python has a large and active community, providing extensive documentation, libraries (such as **`os`**, **`shutil`**, **`subprocess`**), and frameworks (like Selenium, Requests) for various automation tasks.
        5. **Learning Curve:**
            - **Batch Scripts:** Generally easier to learn for simple tasks due to its straightforward syntax.
            - **Python Automation Scripts:** May have a steeper learning curve for beginners, but it offers more flexibility and scalability as your automation needs become more complex.
        
        In summary, while batch scripts are suitable for basic automation tasks on Windows, Python automation scripts offer a more powerful and cross-platform solution with a broader range of capabilities and community support. Python is often preferred for automation due to its readability, versatility, and extensive ecosystem.
        
        </aside>
        
3. **`Automation Script`:**
    - **Definition:** An automation script is a script specifically designed to automate a particular task or set of tasks. It combines the principles of automation and scripting to streamline processes. Automation scripts are written to perform actions automatically, following a predefined sequence of steps.
        
        <aside>
        💡 Components of automation scripts
        
        For a script to run, you specify the following components:
        
        - A launch point that defines the context for the script to run
        - Variables and corresponding binding values
        - Source code written in a supported scripting language
        
        **`Launch point`**
        
        A launch point defines the execution context for a script, for example when a business object is updated or a value is entered into a field. Five types of launch point are supported and the Automation Scripts application provides a separate wizard application for creating each type of launch point.
        
        **`Variables and binding values`**
        
        You can specify the variables that determine how information is passed into or received from a script in the wizard applications. Variables are not mandatory, but when you use variables it simplifies the amount of code to be written and is easier to reuse the code.
        
        **`Source code`**
        
        You can write source code in an external application and import it into the Automation Scripts application. Alternatively, you can enter code directly into the **Source Code** field in the wizard applications. The source code must be written in the languages that are supported by the following script engines:
        • Mozilla Rhino, version 1.6 release 2
        • Jython, version 2.5.2
        
        for full context read here: https://www.ibm.com/docs/en/maximo-for-utilities/7.6.0?topic=SSLLAM_7.6.0/com.ibm.mbs.doc/autoscript/c_automation_scripts.htm
        
        </aside>