
__NOTE__

Please move the related content to issues.

## Implementation

Lifecycle management for BaseController and BaseView

## Navigation

### Problem of Preview

- Sometimes, it comes out with `NO_ROUTE` even if the destination is already set.
- After the first time navigating successfully, it occasionally fail to start navigation again, or starting for multiple times. The condition is not clear yet.
- It can rush inside the iBeacon area.

### General and Wheelchair Mode

- Since it is directly using JavaScript, the same source code from `BlindViewController` used for starting navigation can only draw the route.
- The source code of `HLPWebView` is available, but the parameters are not clear yet, but the document for it is not clear.

### Voice Guide

The description is generated from the server when finished navigating through the route.

It is supposed to generate it anywhere 3 meters away from the entrance as the next feature.

## Settings

### Settings from NavCog3

The settings are loaded on initialization, but not adjustable yet.

There are nearly fifty parameters related to HLPLocation. It would be a huge problem to move all those into Miraikan app, but the SettingViewController is not displayed after being instantiated from storyboard.

Temporarily, it could be hacked from BlindViewController, accessed from the `settingButton`, but it will cause UI crash when pressing the "Back" button. The potential reason is that some notifications are not posted properly.

Currently, only Preview Speed and Speech Speed are adjustable on Miraikan app, which is safe for testing.

## Others

### Documentation

It is kind of hacking by using issue to hold the wiki media, but it's easier to manage comparing to another repository.

In fact, it is considered at the beginning to create doc, excel, and ppt file on Box, but it might be difficult for external developers.

Here are some suggestions about documentation:

- There is a "documentation" label for issues. It might be easier to show source code and media.
- A team CDN might be helpful for managing the media.

### Web API

Instead of using local JSON file, the Web API should be applied for all those schedules when available.
