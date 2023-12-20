The TS Pico recognizes the standard TS 2068 BASIC LOAD, SAVE, VERIFY and MERGE commands.

## LOADing Files
* LOAD “”
* LOAD “filename”
* LOAD “filename” CODE 65000,255
Once you’ve mounted a TAP file, you can use the LOAD command with any of the files in the TAP file.

Do not include the “tpi:” prefix when loading a file.

You can use any of the LOAD command options as documented in the TS 2068 manual.

## SAVEing Files
* SAVE “filename”
* SAVE “filename” LINE 10
* SAVE “filename” CODE 65000,255
Similar to the LOAD command, the TS Pico recognizes TS 2068 standard SAVE commands and options.

Note: As of this writing, SAVE will create a new TAP file with the file name provided. The TS Pico does not yet SAVE to a mounted TAP file.

## VERIFY and MERGE
The TS Pico recognizes and performs both VERIFY and MERGE commands. Refer to the TS 2068 manual for details on how to use these commands.
