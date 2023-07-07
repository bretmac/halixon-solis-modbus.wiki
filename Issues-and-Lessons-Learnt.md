# ESP-IDF

During the configuration of the ESF-IDF Visual Studio Code extension this message kept on appearing:

"C:\Espressif\tools\idf-python\3.11.2\python.exe -m pip" is not valid. (ERROR_INVALID_PIP)

![ESP-IDF Install Issues](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/46981893-fbac-4290-ad1d-4416fa822855)


A Google search found this:

`C:\Espressif\tools\idf-python\3.11.2\python.exe -m ensurepip --upgrade`

It fixed the problem.


# Serial Port Logging

.NET 6 you need to install the Microsoft.Windows.Compatibility from nuget in order to use SerialPort.

I need to look at a cross platform approach instead of doing this.


# Visual Studio Code C/C++ IntelliSense Errors

After creating a new project I kept getting this error in the "Problems" window of Visual Studio Code:

```identifier "CONFIG_FREERTOS_HZ" is undefined C/C++ [Ln XXX, Col XXX]```

The code built fine but when you open the source file the problem appeared.

It seems you have to configure the IntelliSense plugin.

View/Command Palette...

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/ce0808fe-4b77-45de-8936-bed7524eed68)

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/b9c66df4-050f-4d6e-9fa6-59d01c691830)

This adds this attribute ```"compileCommands": "${workspaceFolder}/build/compile_commands.json"``` to the ```.vscode\c_cpp_properties.json``` file.

Problem solved.
