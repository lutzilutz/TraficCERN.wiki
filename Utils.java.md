A set of utils : a log, and a integer parser.
### Fields
- `PrintStream log` : represents the stream of prints into the log.
### Methods
- `static void initLog()` : initialize the log file, creating one if non-existing, or writing new entries at the end of it.
- `static void log(String text)` : logs the given `text` into the log, and prints it in the terminal.
- `static void log(Exception e)` : logs the given exception `e` into the log, and prints it in the terminal.
- `static int parseInt(String number)` : returns a integer, represented by the string `number`.