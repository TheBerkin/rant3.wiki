The Rant repository includes a REPL (Read-Evaluate-Print-Loop) console application for testing Rant patterns, called RantConsole. It has the ability to evaluate user input and execute files containing Rant code.

##Usage

RantConsole accepts the following command-line arguments:
```
RantConsole [-dicpath=DICTIONARY_PATH] [-file=PATH_TO_FILE] [-nsfw] [-wait] [-main]
```
* `-dicpath`: Specifies the path to the vocabulary that the engine should use.
* `-file`: Causes the application to open and execute the file at the specified path.
* `-nsfw`: Specifies that the engine should include NSFW entries when loading dictionary files.
* `-wait`: (-file mode) Indicates that the application should wait for the user to press a key before closing.
* `-main`: Indicates that only the `main` channel output should be displayed.