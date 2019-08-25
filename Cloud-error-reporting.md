## Overview

EliteLogAgent has a built in error reporter. This function reports exceptions (basically, everything which is logged as "error" in logs) to a central server for analysis. This allows project developer (me) to see and analyze rare errors which a user may have not noticed or had not bothered to report, and react quickly to significant issues

## What data does it collect?

The logger collects following data:
* Application version
* Exception type/message
* Place in code where exception happened (stack trace)
* For exceptions caused by incorrect data: 'payload' of the message (your game character data) which caused error
* Commander name/ID where relevant to error

Logger *does not* collect:
* Actual real-life names
* Emails
* API keys
* IP addresses
* Any other personal information pertaining to player and/or PC

Note: exception data may contain:

* Path to journal file which caused error (in case of journal read exception)
* Exception message with your language

## What services does the data pass through?

1. Microsoft Azure
2. logz.io

## How long is the data stored?

3 days (logz.io free tier)

## How to disable sharing of any data?

1. Open settings
2. Uncheck "Report errors to Cloud service" checkbox
3. Save settigns (OK or Apply)
4. Restart application