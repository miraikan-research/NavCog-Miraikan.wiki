## Miraikan UI Overview

![ui_overview](https://user-images.githubusercontent.com/87963922/147447079-caba0fbd-5e74-4fd7-9cc6-02bb799c93c0.gif)

_Note_

Those UI below are designed and implemented, even just for testing.

Menu items that are not implemented are showing gray color and not selectable.

Tab items that not implemented are using BlankView.

### Home

**Login**: 

A test page that allows users to change "isLoggedIn" status.

This should be implemented with real login functions that communicate with Web API in the future.

Also, a logout function should be implemented somewhere as well.

This one would be disappeared after logged in.

**Special Exhibitions** and **Events**: 

- Home: A list of exhibition / event available on that day.
- Content: The WebView for each exhibition / event.

**Miraikan Today**:

- Currently, only dummy data is available for the events on that day.
- The list: includes times, places and event names. Floor maps and details are available for each event.
- Local notification: this would be showing 5 minutes before the event. Tap to show the event details.

**Permanent Exhibitions**: 

- Level 1: List of categories, and description for each category.
- Level 2: List of exhibitions. Descriptions for Blind mode are different to other modes.
- Floor selection: for those exhibitions available on multiple floors.
- Content: A WebView for each exhibition. It uses raw text for Blind mode, and the exhibition page of Miraikan for other modes.

**Current Position**:

- Showing current position on map view.
- Future plan: read out the description when getting closed to a exhibition.

**Settings**:

- Implemented: A radio group for route mode selection
- Future plan: displaying route history based on user profile

**About Miraikan**: A WebView that displays the about page of Miraikan website.

**About the app**: license for icons is described.

### Login

The same as "Login" in home menu, which would also be disappared after logged in.

### Ask AI

![ask_ai](https://user-images.githubusercontent.com/87963922/147452554-1f899282-a7b6-465c-a5ac-80f8fbd9a26a.gif)

This will start AI Dialog for navigation, and start navigation when asking for a specific destination.

The dialog should be displayed automatically when tapping the tab, and mannually by tapping the button.

## UI for Blind Mode

![ui_blind](https://user-images.githubusercontent.com/87963922/147447203-1ee07e6f-8ae7-48de-a4ef-8cfa544ce110.gif)

### Header Jump

This function is implemented for Home and Permanent Exhibitions.

For Permanent Exhibitions, it uses headers for Exhibition titles, and it is implemented into a different class than the General Mode.

### Accessibility Label

The menu items not implemented is read as "not implemented".

### Descriptions

For Permanent Exhibitions, it has more detailed introduction and summary about the outlook for each one.

However, the exhibiton list is slightly different than it is on server side.

_The exhibitions not available on the list_

- Opinion Bank
- Particles
- Geo-xxx and Oval Brigde

Those are considered to be completed in the future, and left blank on the current version.

_The exhibitions not available on the server_

- Rocket

Since the nodeId that managed by server side is used as the primary key for each exhibition, this exhibition would not be showing until it is available.

In addition, the availability is checked on NavCog3 exhibition list.

## UI For Navigation and TTS

### Navi Settings

![navi_setting](https://user-images.githubusercontent.com/87963922/147447589-7370dd11-9628-44ac-840e-1545f73dadc2.PNG)

There is an icon on the top-right corner for navigation settings

- Current Location: the latlng and floor, or "Outside of iBeacon area".
- Preview switch: preview on/off
- Preview Speed: speed of preview
- Speech Speed: speed of TTS
- Voice Guide switch: turn it on for exhibition description TTS.

### "Navigate to this exhibition" Button

_The exhibition is on one specific floor_

It will start navigation directly.

_The exhibition is on multiple floors_

It will open a floor selection view, and start navigation after selecting floor.

### Voice Guide

This view is for exhibition description TTS. It allows users to play, stop, and rollback the tracks.

_Implemented in Miraikan app_

- The switch in Navi Settings
- The "Voice Guide" view

_Implemented in NavCog3 `BlindViewController` / `ViewController`_

- The button on bottom-right corner

### Languages

_Destinations_

- Title and descriptions: available in Japanese and English.
- Descriptions for Blind Mode: only available in Japanese.

_Special Exhibitions and Events_

- Files are available in All Languages (JA, EN, CN, KR), but only the Japanese version has complete details.

_UI Languge_

- Japanese and English languages are available.


### Icons

![IMG_0264](https://user-images.githubusercontent.com/87963922/147447671-63d73e76-dba7-4390-989b-a638ed9f7348.jpeg)

- TabBar Icons: from Icons8
- "Sound / Mute" button for Voice Guide: from Icons8
- Others: SF Symbol
