Little Test Creator can be used through the console or as a GUI application. 

# Console
The options, input file, and output file must be passed as arguments.

```console
LittleTestCreator.Console.exe --format InputConverter SourceFile.rtf OutputFile.csv
```

## Options

 * **--format (-f)**: Parse source file using ``format`` specified. Possible values: ``Kahoot``, ``Kitty``, ``OsConcepts`` (default).
 * **--skip-page-breaks**: Number of page breaks to skip (only if ``Kitty`` format is used). Default is ``0``.
 * **--output (-o)**: Path of file to output messages to. If no path is specified, output is displayed in console (default).

# GUI
The GUI is simple to use and allows for the same options as the console application to be used. After the options and files paths are set, you just need to click "Convert" to generate the output file.

![Little Test Creator GUI](https://i.imgur.com/rsP8mBX.png)