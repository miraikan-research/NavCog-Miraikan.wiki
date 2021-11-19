## Singleton

### ExhibitionDataStore

[link](https://github.com/miraikan-research/NavCog-Miraikan/blob/main/Miraikan/Utils/ExhibitionDataStore.swift)

**schedules and events**: Initialized in Home page for local notification, and displayed in Miraikan Today page.

### HLPLocationManager (NavCog3)

Originally started from NavCog3's InitViewController, but it caused app crash due to incompatible path with Miraikan app.

Now, it is started from MiraikanController.

## Utility

### Variables

**isLoggedIn**: Login Status

**routeMode**: Getting RouteMode from user `UserDefault`

### JSON

`readJSONFile`: 

- Type specified: converts JSON data to Swift model.
- Without type: returns dictionary.

**decodeToJSON**: decodes data retrieved from HTTP to Swift model

### Image Size

`calculateScaleFactor`: resize image to fit the layouts.

### HTTP

| Parameter | Description |
| --- | --- |
| host | The server to request |
| endpoint | The URL to request |
| params | The parameters inside the URL |
| method | HTTP method (GET, POST, PUT, DELETE, etc...) |
| headers | HTTP headers (language, format, etc...) |
| body | The data content  |
| success | The callback function for after successful request |
| fail | The callback function for after request failure |

### Date and Calendar

- Convert between Date string and Date.
- Generating `DateComponent` like `year`, `month` and `date`.
- Determine the weekends and public holidays.

### Usage for NavCog3

Those functions are declared with `@objc` in purpose of easier access from NavCog3.

`openTalk(eventId: String)`: 

Open Communicator Talk from local notification.

The notification is handled here: 

https://github.com/miraikan-research/NavCog-Miraikan/blob/f131df42fe67b51d474a67a18648f04f62b27872/NavCog3/AppDelegate.mm#L135-L144

`simplePrint(text: String)`: (Source code to be updated)

Print without timestamp.

