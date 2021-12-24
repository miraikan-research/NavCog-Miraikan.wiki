# Overview

This project is mainly divided into two parts:

## NavCog3 (Tool, FP, Preview)

### Link

_Please check for details in [NavCog3 page](https://github.com/miraikan-research/NavCog-Miraikan-Backup/wiki/NavCog3)_

### Summary
This is the original project cloned from [hulop](https://github.com/hulop/NavCogIOSv3).

The maps, localization and navigation functions are implemented in this part.

Those ViewControllers under NavCog3/ are being used by this app:

- WelcomeViewController: Initialize the settings when the app is launched

- DownloadViewController: Download the maps on the first launch

- ViewController: Currently used as the map view for General and Wheelchair mode

- BlindViewController: Used as the map view for Blind mode

## Miraikan

This part includes UI and utilities specifically designed for Miraikan.

When all the functions are implemented, the users can get the latest updated schedules, call staff, navigate to any exhibition or facilities, and view their navigation histories.

Currently, some pages are left blank, because the designation is not decided.

Here is an overview of Miraikan.

### UI

**Home**: The main part of the app for events, exhibitions, settings and navigation.

**Ask AI**: Opening the AI Dialog for navigation.

**Ask Staff / SC**: Not available yet.

### Data

**JSON on Miraikan website**: 

This is available for Events and Special Exhibitions. The files are available for Japanese, English, Chinese Simplified and Korean languages, but the complete details are online available in Japanese.

**Local JSON**:

The files are created for most of events and exhibitions. 

Please check about [Data and Models](https://github.com/miraikan-research/NavCog-Miraikan/wiki/Data-and-Models) for more details.

**Serverlist**:

This JSON file would be read by NavCog3's server configuration functions.

### Utils

**static variables and functions**

**singletons**

**adaptors**

**other tools and files**

### Components

**Base**: To be inherited by specific classes.

**Customized**: To be used for specific designation and functions.

Please refer to [Components](https://github.com/miraikan-research/NavCog-Miraikan/wiki/Components) for more details

The details about the project are introduced in [Miraikan](https://github.com/miraikan-research/NavCog-Miraikan-Backup/wiki/Miraikan) page.