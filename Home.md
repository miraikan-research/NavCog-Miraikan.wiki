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

Here are the pages available now:

**Home**

**Special Exhibitions**: WebView available

**Events**: WebView available

**Miraikan Today**

**Exhibitions**: Description for blind mode is only available for 3F.

**Settings**: Mode Selection is available

**About Miraikan**: WebView available

**About the app**: license for icons is displayed

The details about the current process are introduced in [Miraikan](https://github.com/miraikan-research/NavCog-Miraikan-Backup/wiki/Miraikan) page.