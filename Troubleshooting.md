### Known issues
* After an update, application may cause Windows SmartScreen prompt stating "Unknown publisher". This is happening due to:
  1. application executable being downloaded 'from Internet' from the Windows Defender viewpoint
  1. the application not being signed (tracked under [#13](../../issues/13))
* Commodity, outfitting, shipyard data will not be passed until you open Commodity screen on station. This is a limitation of Journal method of data sourcing

### How to find logs

Application logs for ClickOnce (installed) version are located in your `AppData\Roaming` folder (usually `C:\Users\<username>\AppData\Roaming\EliteLogAgent\Log`). To find them, you can use shorthand `%appdata%\EliteLogAgent\Log` (just copy-paste that to Explorer).

Logs of portable (.zip) version are written at same location as the app

### Common hints
* Log level changes require app restart
* Ensure that the API keys are highlighted with green (click "Validate" after inputting API key):
  ![screenshot](https://cdn.discordapp.com/attachments/448396053629239296/470148389309251584/unknown.png)