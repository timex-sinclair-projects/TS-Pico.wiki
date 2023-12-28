## TS Pico Documentation

* [General Description and Operation](/timex-sinclair-projects/TS-Pico/wiki/General-Description-and-Operation)
* [Installing the TS Pico](/timex-sinclair-projects/TS-Pico/wiki/Installing-the-TS-Pico)
* [Exploring the TS Pico](/timex-sinclair-projects/TS-Pico/wiki/Exploring-the-TS-Pico)
* [Using the TS Pico](/timex-sinclair-projects/TS-Pico/wiki/Using-the-TS-Pico)
* [LOADing and SAVEing Files](/timex-sinclair-projects/TS-Pico/wiki/LOADing-and-SAVEing-Files)
* [File and Directory Management](/timex-sinclair-projects/TS-Pico/wiki/File-and-Directory-Management)
* [Troubleshooting](/timex-sinclair-projects/TS-Pico/wiki/Troubleshooting)
* [Reporting Issues](#reporting-issues)
* [ZX Spectrum Mode](/timex-sinclair-projects/TS-Pico/wiki/ZX-Spectrum-Mode)
* [SD Card](/timex-sinclair-projects/TS-Pico/wiki/SD-Card)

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

### Filename and Directory Limitations and Suggestions

#### Filenames
The Timex/Sinclair has a 10 character limit for filenames. 
* Ensure any filename (TAP files or the files within them) are 10 characters long or less.
* Avoid using non-alphanumeric characters. They tend to make typing the filename more difficult.
* The .tap extension does not count toward the 10 character limit.

#### Directories
The same 10 character limit applies to directory names.

The TS Pico will display directories as pages of 20 lines. If a directory contains more than 17 files, it will be split across multiple screens. You'll be prompted at the end of each screen if you wish to continue to the next.

* Limit directory names to 10 characters or less
* Use subdirectories to manage your programs

## Reporting Issues

Please report issues, request feature enhancements through the [Issues](/timex-sinclair-projects/TS-Pico/issues) feature.

Include enough detail so we can replicate the issue.