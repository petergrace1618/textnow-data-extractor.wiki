# TextNow Data Extractor

Or `tde` for short, is a Python script that extracts the call, text, and media message history from a TextNow data disclosure package and outputs it in human-readable format. 

### The Necessity

I decided to sue someone in small claims court for giving away some of my belongings. To prepare for a potential court hearing, I needed evidence that clearly showed:

1. That the defendant admitted giving my belongings away to some people she claimed were my friends, and 
2. That I didn't send anyone to the apartment to pick up any of my things. 

I could have taken screen shots of my calls and texts from that night, but pictures can be altered and messages can be deleted. But more importantly, I needed superior evidence to obviate a situation where it was her word against mine. 

To that end, I [requested](https://petergrace1618.github.io/gotcha-gupta/docs/textnow-data-disclosure-email/) my call and text message history directly from my cell phone provider using the same method that a law enforcement agency or an attorney would use to subpoena the records.

### The Package

I only needed my call and text message history from November 2 2024 to November 4 2024 (the dates of ["the incident"](https://petergrace1618.github.io/gotcha-gupta#incidentum)), but a representative informed me that they were unable to limit the request to a specific timeframe. As a result, the data disclosure package includes all retained account data spanning the dates from March 4 2016 to March 19 2025, and is just over 1.2 GB uncompressed.

The pertinent data is spread across multiple files: 

- Call logs are stored in `calls.json`, 
- Text message logs in `messages.json`, 
- Contact data in `user_shard.json`, and 
- Voicemails in the `voicemail/` directory. 

Not only that: 

- The logs are stored in Javascript Object Notation (JSON), 
- Timestamps are in UTC format (Greenwich Mean Time), and
- Voicemail filenames contain a Globally Unique Identifier (GUID). 

For example (phone numbers have been redacted for privacy concerns), 

- A single call in `calls.json`:
```
{
    "start_time": "2024-11-03T09:43:33.000+00:00",
    "duration": 45.0,
    "caller": "+1503344XXXX",
    "called": "+1503756XXXX"
}
```

- A text message in `messages.json`:
```
{
    "username": "petergrace",
    "device_id": "",
    "direction": 1,
    "contact_value": "+1503344XXXX",
    "contact_name": "Gyps",
    "date": "2024-11-03T09:04:34.000Z",
    "message": "Hey, your friend came over and I gave em some of your stuff.",
    "read": 1,
    "deleted": 0
}
```

- A contact entry in `user_shard.json`:
```
  {
    "contacts": [
      {
        "contact_value": "+1503344XXXX",
        "name": "Gyps"
      },
      ...
    ]
  }
  ```

- And a filename in the `voicemail/` directory:
```
13e452d9-8ab5-4399-98a5-edc02049e8b3_1503756XXXX_%2B1503344XXXX.wav
```

Definitely not something a small claims court judge would even consider reading. 

### The Solution

I leveraged my software developer skills to create [Textnow Data Extractor](https://github.com/petergrace1618/textnow-data-extractor.git) to output the results in human readable form. A live example of the script output can be found [here](https://petergrace1618.github.io/gotcha-gupta/docs/incident-calls-and-messages.html).


