I have taken close attention to the software design of the USB to make it as easy as possible to add support for almost any IRC client.

# Requirements to the IRC client

For any client that logs the communication to a file it's dead-simple to add support for it. This is the type of client this article will deal with. Any other client would need to be extended by plugins or something similar. That would however surpass the scope of this article.

# How to add support to USB for any logging IRC client?

## Overview

1. Take a look at the [contribution guidelines]() to set up your project and find out how to properly contribute to this project.
2. In the package `de.targodan.usb.io.processing` create a new class `IRCLIENTMarshaller` implementing the interface `Marshaller` where "IRCCLIENT" should be replaced by the name of the IRC client you want to add.
3. In the package `de.targodan.usb.io` create a new class `IRCCLIENT` implementing the interface `IRCClient` where "IRCCLIENT" should be replaced by the name of the IRC client.
4. In the class `de.targodan.usb.io.IRCClientRegistry` in the function `void init()` register your implementation of `IRCClient` via the `registerClient(IRCClient client)` function.
5. Write some unit tests for your classes.

Done. Now your client should show up in the settings window and be selectable.

## In detail

Let's look at the procedure in greater detail. If at any point you are unsure about how to implement something feel free to take a look at the classes `de.targodan.usb.io.processing.HexchatMarshaller` and `de.targodan.usb.io.Hexchat`.

### Create the marshaller

In the package `de.targodan.usb.io.processing` create a new class `IRCLIENTMarshaller` implementing the interface `Marshaller` where "IRCCLIENT" should be replaced by the name of the IRC client you want to add.

The marshaller you are creating is a simple text marshaller, so it should expect to be given a `String` please handle the argument accordingly. Your marshaller will get one line of the config file at a time. Its task is to take that line and create an instance of `de.targodan.usb.io.processing.IRCMessage` representing that line. It will need to extract the date and time, the name of the sender and the message content from that line and construct an `IRCMessage` accordingly.

One important thing: Should the line in the log file represent an event like "User X joined" or "User Y disconnected", i. e. anything that is not an actual message make sure that the `fromUser` is set to `"*"`.

Feel free to let yourself be inspired by or reuse code from the class `de.targodan.usb.io.HexchatMarshaller`.

### Create the config wrapper

In the package `de.targodan.usb.io` create a new class `IRCCLIENT` implementing the interface `IRCClient` where "IRCCLIENT" should be replaced by the name of the IRC client.

This class provides features to look up whether or not the IRC client is currently installed, where the default logfile is located and which marshaller to use.
The `getMarshaller()` method should just return an instance of the marshaller you wrote in the previous step.
The `getName()` method should return the name of the IRC client.
For implementation tips and inspiration for the other two methods (`isInstalled()` and `getFuelratsLogfilePath()` take a look at the implementation in `de.targodan.usb.io.Hexchat`.
Keep in mind that we want the USB to work on multiple operating systems. Use the classes `de.targodan.usb.io.OperatingSystem` and `de.targodan.usb.io.PathSanitizer` to help you with that.
Of course you only need to concern yourself with the operating systems that the particular IRC client supports.

### Register your IRC client

Just add the `IRCClient` implementation you wrote in the last step to the `de.targodan.usb.io.IRCClientRegistry` like so:

```java
    private static void init() {
        if(IRCClientRegistry.isInitialized) {
            return;
        }
        // ...
        IRCClientRegistry.registerClient(new YOUR_IRC_CLIENT_HERE());
        IRCClientRegistry.isInitialized = true;
    }
```

### Test it

Please add some unit tests, especially for the marshaller to make sure it works correctly. Again feel free to take inspiration from existing unit tests for the class `de.targodan.usb.io.processing.HexchatMashaller`.