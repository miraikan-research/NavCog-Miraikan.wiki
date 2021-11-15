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

# Home

data: (Enum)
 
- MenuSection 

# Miraikan Today

data: (json)

- schedule
- event
- floor_map

# Exhibitions

data: (json)

- exhibition
- exhibition_category

# Settings

data: (enum)

- RouteMode

icons used: 

- radio_checked, 
- radio_unchecked

super class: BaseView

components: 

- RadioButton

# About

**Note**: Only those icons for tab items are downloaded from icons8