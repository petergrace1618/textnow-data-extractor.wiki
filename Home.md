# Textnow Data Extractor Wiki

### The Necessity

For reasons more fully explained [here](https://petergrace1618.github.io/gotcha-gupta), I decided to sue someone in small claims court because she gave away some of my belongings. 

She admitted giving it away in several text messages and a voicemail to some people whom she claimed were friends of mine; then a week later, she denied giving it away despite the texts and voicemail admitting she did; and furthermore, I did not send anyone to pick up any of my belongings. 

So to prepare for a potential court hearing, I needed evidence that clearly showed two things: one, she admitted giving my belongings away; and two, I didn't contact anyone for the purpose of sending them to pick up any of my things. I could have taken screen shots of the text messages, but pictures can be altered; and, given her past prevarication, I wanted to obviate a situation where it was her word against mine. 

So to that end, I requested my call and text message history directly from my cell phone provider using the same method that a law enforcement agency or an attorney would use to subpoena the records.

Here is the email confirming receipt of the data disclosure package.

![TextNow data disclosure email](textnow-data-disclosure-email-1.png)

### The Package

I originally just wanted the call and text logs from Nov 2 2024 to Nov 4 2024 (the dates of "the incident", i.e. the cause of action of my claim), but I was informed that they are unable to limit the request to a specific timeframe. As a result, the package I received spans the dates Mar 4 2016 to Mar 19 2025 and is just over 1.2 GB uncompressed; it includes all retained account data, and has the following file structure:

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

As one might surmise, the call logs and text message logs are stored in `calls.json` and `messages.json`, and voicemails are stored in the `voicemail/` directory. To complicate things, the logs are stored as JSON (Javascript Object Notation); the timestamps are in UTC format (basically Greenwich Mean Time); the voicemail filenames contain a GUID (Globally Unique Identifier); and contact data is one of many attributes in `user_shard.json`. 

For example, the following snippets are JSON objects representing:

- A single call in `calls.json`
```
{
    "start_time": "2024-11-03T09:43:33.000+00:00",
    "duration": 45.0,
    "caller": "+1503344XXXX",
    "called": "+1503756XXXX"
}
```

- A text message in `messages.json`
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

- A filename in the `voicemail/` directory
```
13e452d9-8ab5-4399-98a5-edc02049e8b3_1503756XXXX_%2B1503344XXXX.wav
```

- And a contact entry in `user_shard.json`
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
        "contact_value": "+1503344XXXX",
        "name": "Gyps"
      },
      ...
    ]
  }
  ```

Definitely not something a small claims court judge would even consider reading. 

### The Solution

I leveraged my software developer skills and created [Textnow Data Extractor](https://github.com/petergrace1618/textnow-data-extractor.git)&trade;, a Python script to merge the abovementioned files and output the result in human-readable form. For example, given the above snippets the script would output the following transcript.

```
Gyps +1503344XXXX —> Me
[Sun Nov 03 2024 01:04:34 AM PST]
"Hey, your friend came over and I gave em some of your stuff."

INCOMING CALL: Gyps +1503344XXXX
[Sun Nov 03 2024 01:43:33 AM PST]
DURATION: 0m 45s

VOICEMAIL: +1503344XXXX
[Sun Nov 03 2024 01:44:19 AM PST]
FILENAME: textnow-data\voicemail\13e452d9-8ab5-4399-98a5-edc02049e8b3_1503756XXXX_+1503344XXXX.wav
```

Much better. In fact, the fulfillment of the script's intended purpose, Textnow Data Extractor's *raison d'etre*, i.e. a transcript of the call and text messages logs of "the incident," can be found [here](https://petergrace1618.github.io/gotcha-gupta/docs/incident-calls-and-messages.html).


