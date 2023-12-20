## TS Pico Documentation

* [General Description and Operation](/timex-sinclair-projects/TS-Pico/wiki/General-Description-and-Operation)
* [Installing the TS Pico](/timex-sinclair-projects/TS-Pico/wiki/Installing-the-TS-Pico)
* [Exploring the TS Pico](/timex-sinclair-projects/TS-Pico/wiki/Exploring-the-TS-Pico)
* [Using the TS Pico](/timex-sinclair-projects/TS-Pico/wiki/Using-the-TS-Pico)
* [LOADing and SAVEing Files](/timex-sinclair-projects/TS-Pico/wiki/LOADing-and-SAVEing-Files)
* [File and Directory Management](/timex-sinclair-projects/TS-Pico/wiki/File-and-Directory-Management)
* [Troubleshooting](/timex-sinclair-projects/TS-Pico/wiki/Troubleshooting)

### Quick Start

The TS Pico extends the Timex/Sinclair BASIC LOAD and SAVE commands to communicate between the computer and the Pico. TS Pico commands are prefixed with _tpi:_.

#### Power Up

The TS Pico takes longer than the computer to start. As a result, your TS 2068 will look like it's locked up or has a hardware issue. This is normal.

A special circuit on the board holds the RESET line high for about 2-3 seconds, giving the Pico enough time to boot. After the 2-3 seconds, your computer will restart and you should see 3 copyright notices.

### Mounting TAP files and LOADing programs

The TS Pico uses TAP files. TAP files emulate physical tape and contain the same data blocks as tapes.

Loading a program with the TS Pico is a two-step process: first you must load ("mount") the TAP file, then you must load the program(s) within the TAP file.

For instance, to load Frogger, you would type:
1. LOAD "tpi:frogger.tap" - this command prepares the TAP file for your use (mounts is).
2. LOAD "" - this command loads the first program within the TAP file.
