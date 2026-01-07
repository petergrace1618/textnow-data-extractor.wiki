# Textnow Data Extractor Wiki

### The Necessity

For reasons more fully explained [here](https://petergrace1618.github.io/gotcha-gupta), I decided to sue someone in small claims court because she gave away some of my belongings. 

She admitted giving my things away in several text messages and a voicemail to some people whom she claimed were friends of mine. Then a week later, she denied giving my things away despite the texts and voicemail she sent.

To prepare for a potential court hearing, I needed evidence of her admission. I could have taken screen shots of the text messages, but pictures can be altered; and, given her past prevarication, I wanted to obviate a situation where it was her word against mine. 

So to that end, I requested my call and text message history directly from my cell phone provider using the same method that a law enforcement agency or an attorney would use to subpoena the records.

Here is the email confirming receipt of the data disclosure package.

![TextNow data disclosure email](textnow-data-disclosure-email-1.png)

### The Package

I originally requested records for Nov 2 2024 between 00:00 and 23:59 Pacific Standard Time, but was informed that they are unable to limit the request to a specific timeframe. 

Consequently, the package spans the dates Mar 4 2016 to Mar 19 2025 and is ~1.2 GB uncompressed. It includes all retained account data in the following file structure:

```
client_logs/
media/
voicemail/
calls.json
central.json
inventory.json
ips.json
messages.json
user_profile.json
user_shard.json
```

As one might surmise, the call logs and text message logs are stored in `calls.json` and `messages.json`, and voicemails are stored in the `voicemail/` directory. To complicate things, the logs are stored as JSON (Javascript Object Notation); the timestamps are in UTC format (basically Greenwich Mean Time); the voicemail filenames contain a GUID (Globally Unique Identifier); and contact data is in `user_shard.json`. 

Examples:

- `calls.json`:
```
{
    "start_time": "2024-11-03T09:43:33.000+00:00",
    "duration": 45.0,
    "caller": "+15033449503",
    "called": "+15037564626"
},
```

- `messages.json`:
```
{
    "username": "petergrace",
    "device_id": "",
    "direction": 1,
    "contact_value": "+15033449503",
    "contact_name": "Gyps",
    "date": "2024-11-03T09:04:34.000Z",
    "message": "Hey, your friend came over and I gave em some of your stuff.",
    "read": 1,
    "deleted": 0
},
```

- `voicemail/`:
```
13e452d9-8ab5-4399-98a5-edc02049e8b3_15037564626_%2B15033449503.wav
```

- `user_shard.json`:
```
  {
    "users": [...],
    "user_attributes": [...],
    "sessions": [...],
    "subscriptions": [...],
    "identities": [...],
    "devices": [...],
    "contacts": [
      {
        "contact_value": "+15033449503",
        "name": "Gyps"
      },
        ...
    ]
  }
  ```

Not exactly human-readable format, and I needed something a small claims court judge would consider reading, so...

### The Script

I utilized my software developer skills to create [a Python script](https://github.com/petergrace1618/textnow-data-extractor.git) that merges the above files and outputs it in human-readable form. For example, the script converts the previous excerpts into the following.

```
Gyps +1503344XXXX —> Me
[Sun Nov 03 2024 01:04:34 AM PST]
"Hey, your friend came over and I gave em some of your stuff."

INCOMING CALL: Gyps +1503344XXXX
[Sun Nov 03 2024 01:43:33 AM PST]
DURATION: 0m 45s

VOICEMAIL: +1503344XXXX
[Sun Nov 03 2024 01:44:19 AM PST]
[FILE: textnow-data\voicemail\13e452d9-8ab5-4399-98a5-edc02049e8b3_15037564626_+15033449503.wav]
```

A live example can be found [here](https://petergrace1618.github.io/gotcha-gupta/docs/incident-calls-and-messages.html).

### Epilog

Ironically, my efforts writing the script were in vain, because the defendant ignored my small claim thus making a court hearing unnecessary: I ultimately received a default judgment against her. This however did not stop her from telling someone I know that **she** sued **me** in small claims court.

