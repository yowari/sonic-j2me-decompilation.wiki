# Introduction

In this article/doc/guide/whatever, we discuss the journey on how I reverse engineer the *J2ME* version of *Sonic the Hedgehog* AKA *Sonic the Hedgehog: Part one* (*Sonic the Hedgehog: Part two* is not adressed yet).

Sonic the Hedgehog is one of the greatest video game ever created, and with big success comes lot of ports. Nearly each console have a version of Sonic the Hedgehog game. Generally, when the machine have enough power, the port uses the *Sega Genesis/Mega Drive* emulator to make the game run. When the machine is a potato, it uses a special version rewritten and recompiled for the target (like the *GameBoy Advance* port).

*J2ME* is the platform to develop apps and games on feature phones. It was the standard before Android and iPhones. Back in days, feature phones were so different and heterogenous. Some were very limited in memory, others in CPU, others in screen, etc. Making the game run with the same code was not possible. So different versions of the game has been made available for the platform. We can say that the game run not only on a potato but on a potato salad...

In this project, we focus on the *version 1.0.12*, *build 3805*.

# Tooling

All of the tools used in this guide are run and tested only on **Microsoft Windows 11**. There certainly alternatives on *Linux/MacOS*, it just that didn't take time to look into it.

## JAR file

First we need the **jar** file. I will not show how to get that file because I don't want to have pseudo lawyers knoking my door but I'm sure if you do some search on internet archives you will find it. In my case I have the file named **sonic.jar**.

## Java Development Kit (JDK)

Next, we need to install the [**Java Development Kit 8**](https://www.oracle.com/fr/java/technologies/downloads/#java8). Unfortunately, we could not make it work on the latest and greatest version of Java. The J2ME platform need the game to be compiled to *Java 1.3*. Since Java 9, support for compiling to old versions of Java has been dropped. On the good side, JDK 8 is still maintained and this until 2030.

## Java Wireless Toolkit or Java ME SDK (WTK)

To develop and test J2ME apps, we need to install a [**Java Wireless Toolkit**](https://www.oracle.com/java/technologies/javame-sdk-downloads.html) or what has been renamed later to Java ME SDK (in fact J2ME has been renamed to Java ME but that another story). Multiple versions are available, just note **the last version of Java ME SDK (Java ME SDK 8) dropped the support of MIDP so don't use it**. I recommend use the [**Java ME SDK 3.4**](https://www.oracle.com/java/technologies/javame-sdk/java-me-sdk-v30.html) or [**Java ME SDK 3.0**](https://www.oracle.com/java/technologies/javame-sdk/java-me-sdk-v30.html) if you are on MacOS (not tested) or [**Sun Java Wireless Toolkit**](https://www.oracle.com/java/technologies/javame-sdk/java-me-sdk-v30.html) if on linux (not tested).

Since I'm a thug, I have an old *Sony Ericsson* phone, the *W595* that you can find for less than 20 euro on ebay. I use the [**Sony Ericsson SDK**](https://archive.org/details/semc_java_me_cldc_sdk.2-5-0-6) which should be based on the *Sun Java Wireless Toolkit*. Other constructor SDK can be available but for what we are doing it's really not mandatory.

# Launching the game

## Create a JAD file

To run the game, we first need to create a **jad file**. In my case, next to *sonic.jar* I create **sonic.jad** file. I edit the file with a text editor and put the manifest content we can find on the jar file. Using **7-zip** for example, open the jar file, you can find it in `META-INF/MANIFEST.MF`.

We add 2 lines `MIDlet-Jar-Size` and `MIDlet-Jar-URL`:

- **`MIDlet-Jar-Size`**: The jar file size. Right click on the jar file, click on *Properties*, you can see *size*.
- **`MIDlet-Jar-URL`**: The jar file path.

The result for me looks like this:

```
Manifest-Version: 1.0
Created-By: iFone
MIDlet-Name: Sonic The Hedgehog: Part One
MIDlet-Version: 1.0.12
MIDlet-Vendor: iFone
MIDlet-1: Sonic The Hedgehog: Part One, /icon.png, Sonic
MicroEdition-Profile: MIDP-2.0
MicroEdition-Configuration: CLDC-1.1
MIDlet-Icon: /icon.png
MIDlet-Data-Size: 4096
MIDlet-Jar-Size: 249338
MIDlet-Jar-URL: sonic.jar
```

## Lauching the emulator

Now we can run the game using the `emulator` command. You can find the program on `WTK2\bin\emulator` in you WTK installation folder. In my case, it's in `C:\SonyEricsson\JavaME_SDK_CLDC\WTK2\bin\emulator`. You can use the absolute path to run it while you are on the folder containing your jad file:

```
C:\SonyEricsson\JavaME_SDK_CLDC\WTK2\bin\emulator -Xdescriptor:.\sonic.jad
```

And that it, you should have a Window opening and you can run the game. Enjoy
