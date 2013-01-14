To aid debugging it is possible to tell KeeFox to log your passwords and other sensitive data.

**Be sure to disable the option as soon as you have produced the required logs.**

You can enable and disable this option through the about:config page in Firefox (type "about:config" into your address bar and press enter).

Modify (or create) a preference name called "extensions.keefox@chris.tomlinson.logSensitiveData". Set the value to true to enable sensitive logging and false to disable it.

A warning will be displayed each time you start Firefox if sensitive logging is enabled.

Note that for KeeFox 0.9.5 and below this option could be set via the main options panel and no warning was displayed.
