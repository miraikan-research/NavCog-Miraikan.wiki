# UI Overview

Currently, those pages below are mentioned in Designation Specification Document:

**Home**

- Menu
- Special Exhibitions & Events

**Miraikan Today**

- Schedule for today's events
- FloorMap for the place
- Event details

**Exhibitions**

- Categories
- Exhibitions
- Exhibition Details
- Floor Selection for exhibitions on multiple floors
- Navigation

**Settings**

- Mode Selection
- Route History (not implemented yet)

**About**

- About Miraikan
- About the app

# Home and Tab

**Before and after logging in**

![Loggin In](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/home/home_and_tab.jpeg)

data: (Enum)
 
- MenuSection 
- TabItem

# Miraikan Today

**Schedule Today**

![Schedule Today](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/miraikan_today/schedule_today.jpeg)

**Communicator Talk**

![Communicator Talk](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/miraikan_today/communicator_talk.jpeg)

data: (json)

- schedule
- event
- floor_map

# Exhibitions

**Descriptions for Blind Mode and General Mode for 3F**

![Exhibition Navigation](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/exhibitions/exhibition_description.jpeg)

**Navigation for Single and Multiple Floors**

![Exhibition Navigation](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/exhibitions/exhibition_navigation.jpeg)

**data**: (json)

- exhibition
- exhibition_category

# Settings

![Settings View](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/settings/settings.jpg)

data: (enum)

- RouteMode

icons used: 

- radio_checked, 
- radio_unchecked

super class: BaseView

components: 

- RadioButton

# About

**icons8 license**: only the icons for tab items are downloaded from icons8.

![About Miraikan and App](https://github.com/miraikan-research/Miraikan-Screenshots/blob/main/about/about_pages.jpeg)