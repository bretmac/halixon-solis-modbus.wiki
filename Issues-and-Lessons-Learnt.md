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

# ESP32 UART Event Behaviour

I did not see this during the proof of concept testing but am seeing it now whilst eavesdropping on the Eastron SDM120-Modbus meter.

There are two issues that are important:

## Issue 1 - FIFO Size

The UART FIFO is 128 bytes and the receive threshold defaults to 120.  This means received data more that 120 bytes will get fragmented.  I think there is a bug in the framework too as the receive buffer length on uart_driver_install() has to be one byte bigger than this, else you get an error message logged. Logic tells me this should be >= and not >.  Values higher than this cause a FIFO overflow error event.   The receive buffer size supplied to the drive install is a ring buffer and is used and will start to fill if no read operation takes place.

## Issue 2 - Event Timing

Upon eavesdropping the Eastron meter returns 2 registers with only an 8ms latency from the stop bit from the command to the start bit of the response.  The ESP-IDF gives me one receive event with all the bytes from the command and response.   When the inverter is querying a larger register dump the latency was around 26ms and two events are fired, one for the command bytes and the other for the response.

This is not seen on the logger proof of concept, of course, since the software controls that delay.  For eavesdropping through - some logic will be needed to split packets, and potentially concatenate fragmented packets.

# Format on Save

This is a must!

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/25adf2f2-99ee-425f-a4d6-2852e3949c9a)

# Heap Corruption Detection

Very important feature for checking memory corruption when free() is called.

![image](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/5e0410c5-1ab3-4d7f-9ce4-ca1ce67ff952)

# CMake Embedded Files

I noticed a weird problem today during the http web server development work.  Files were one byte larger than they should be.

Turns out I'd been using EMBED_TXTFILES instead of EMBED_FILES in CMakeLists.txt.

The former NUL terminates the data... D'Oh.

# Request Headers Length

The default 512 bytes is not large enough.  POST requests were failing when submitting the settings form.

1024 gives plenty of headroom.
