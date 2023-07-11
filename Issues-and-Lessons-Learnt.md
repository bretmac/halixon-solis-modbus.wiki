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

# ESP-IDF UART Example Project

I fought with the UART for quite some time.  There are various problems with the uart_events example project which I finally solved.

Firstly the 2048 stack size is not enough.  The program kept on crashing and doing really weird things.  After changing the stack size to 4096 the program was stable.

The second issue is really buggy UART code in the framework.  During the proof of concept code the system behaved very randomly.

The example does not initialise the UART in the correct order.  The only reliable sequence I found is as follows:

```
   uart_set_pin(...);

   uart_param_config(...);

   uart_driver_install(...);
```

# Setting Project Version

[Setting the Project Version](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/misc_system_api.html#app-version)
