## Local Data

### Summary

- The headers without additional description are the filenames that originally in snake_case of JSON files.
- "Description" is a keyword in Swift. Any field named "description" might be replaced by "summary" or "intro".
- Depending on the future plan, those local file might be replaced by database or data from Web API.

### Schedule

| Field | Description | Optional |
| --- | --- | --- |
| time | Scheduled time on that day |
| place | Place ID |
| event | Event ID |
| description | Currently used for need of reservation | ○ |
| on_holiday | Availability on weekends or holiday | ○ |

## Event

| Field | Description | Optional |
| --- | --- | --- |
| id | Referred by schedule as Event ID |  |
| title | Event name |  |
| talk_title | Title for Communicator Talk | ○ |
| image_type | Determine the image size in app |  |
| schedule | All available schedules |  |
| description | Additional information about the schedule | ○ |
| content | Main Content |  |

### FloorMap

| Field | Description | Optional |
| --- | --- | --- |
| id | Place ID referred in schedule |  |
| floor | Floor number |  |
| counter | Mark on the map | ○ |
| title | Name of the place |  |

### ExhibitionCategory

| Field | Description | Optional |
| --- | --- | --- |
| id | URL address of the category |  |
| title | Name of the category |  |
| floor | Floor number | ○ |
| intro | Description of the category |  |

### Exhibition

| Field | Description | Optional |
| --- | --- | --- |
| id | Category ID referred in exhibition |  |
| nodeId | nodeID for HLPLocation |  |
| title | Name of the category |  |
| category | Category ID |  |
| floor | The unique floor number | ○ |
| locations | The `floor`s and `nodeId`s for exhibitions with multiple locations | ○ |
| counter | Mark for the Floor Map |  |
| description | Summary of the exhibition, which is the same on the website |  |
| blind_intro | Summary of the exhibition for visually impaired users |  |
| blind_overview | Description of the outlook for visually impaired users |  |
| blind_detail | Raw text details of the exhibition for visually impaired users |  |

### ExhibitionLocation (Nested model of Exhibiton)

| Field | Description |
| --- | --- |
| nodeId | nodeID for HLPLocation |
| floor | The floor number for the nodeId |

## Temporary Online Data

### Summary

- Those data are currently available online.
- It is "temporary" because those data are from JSON assets instead of Web API.

### The Common Model

| Field | Description | Optional |
| --- | --- | --- |
| imagePc | The URL of the thumbnail picture |  |
| permalink | The URL of the content |  |
| title | The name of the activity  |  |
| start | The start date |  |
| end | The end date |  |
| isOnline | The activity is online or inside Miraikan | ○ |

### Endpoints

**Special Exhibition**: `/exhibitions/spexhibition/_assets/json/ja.json`

**Events**: `/events/_assets/json/[year]/ja.json`

**Note**:
 
- The `year` is for the current year in `YYYY`.
- Both `ja.json` and `en.json` are available. In other words, there are English and Japanese versions.



