## Overview

This function reports exceptions (basically, everything which is logged as "error" in normal logs) to a central server for analysis. This allows project developer (me) to see and analyze rare errors which a user may have not noticed or had not bothered to report, and react quickly to significant issues

## What data does it collect?

The logger collects following data:
* Application version
* Exception type/message
* Place in code where exception happened (stack trace)
* For exceptions caused by incorrect data: 'payload' of the message (the part which contains data about character) which caused error

Logger *does not* collect:
* Names
* Emails
* Any other personal information pertaining to player and/or PC

Note: exception data will contain error information which will be in OS language

## How to disable?

1. Open settings
2. Uncheck "Report errors to Cloud service" checkbox
3. Save settigns (OK or Apply)
4. Restart application