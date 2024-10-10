## Object-Oriented Analysis:

## Entrant
| **Responsibilities**              | **Collaborators**                | 
|-----------------------------------|----------------------------------|
| Join/Leave waiting list for specific event  | Event            | 
| Provide/update personal information such as name, email and optional phone number   | Server                             |
| Upload/Update profile picture    | Server, Camera            |
| Receive notifications about registration status and other relevant event updates  | Server, Event            |
| Accept or decline invitations to participate in events    | Event            |-    |
| View event details or sign up for events by scanning QR codes    | Event, QRCode            |
| Be identified by the device to avoid username/password input    | Server, Camera            |

| **Description**              |       
|-----------------------------------|
|-|


## Organizer
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Create a new event and generate a unique QR code that links to event details     | QRCode, Event    |
| Store hash data of the generated QR code in my database              | QRCode, Server                              |
| View and manage the list of entrants for an event        | Entrants, Event             |
| Set event capacity limits for waiting lists     |Event    |
| Upload, update event posters to provide visual information              | Server, Camera, Event      |
| Send notifications to entrants about registration and waitlist updates        | Server, Event, Entrant       |
| Manage lists of chosen, canceled, and enrolled entrants | Event, Entrants |




## Admin
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Remove events            | Server, Event                               |
| Remove profiles          | Entrant, Server                                |
| Remove images        | Server, Camera                   |
| Remove QR data             | Server, QRCode                               |
| Browse events, profiles, and image        | Entrant, Server, Camera                   |
| Remove facilities that violate app policy       | Server, Event                 |


## Server
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Stores entrant account details            | Entrant                               |
| Manages security       | Admin                              |
| Stores images, QR data     | Camera,  QRCode                 |
| Stores events      | Events                   |



## QRCode
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Scannable QR Code        | Camera   |
| Has content that can be hashed by HashSystem             | Entrant    |




## Camera
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
| Scans QR Code            | QRCode                              |
| Upload profile picture or event images  | Entrant, Event                              |


## Event
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
|          |                             |
|   |                              |
|      |                  |
|     |                  |


## (Class Name)
| **Responsibilities**              | **Collaborators**                |
|-----------------------------------|----------------------------------|
|          |                             |
|   |                              |
|      |                  |
|     |                  |




