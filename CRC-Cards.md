# Object-Oriented Analysis (CRC Cards)

## Event
| **Responsibilities** | **Collaborators** |
|------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
|**Encapsulate all of the data for a single mood event:**| Comment: (Comments.java) keeps the events comments.|

| - all of the info such as title, date (as a string and timestamp), the overlay color, the image URL (if it exists for said mood event), emoji.| Mapper (Mapper.java) on every interaction between the Event objects and the Firestore document maps. |

| - it has all of the mood details such as the mood, mood explanation/description and the social situation.| Database (Database.java) used for saving, updating, loading, and deleting events | EventManager (EventManager.java) used for determining the appropriate emoji and its overlay color based on the mood. |

| - contains all of the user information for a mood post like the mood event's creator’s username.| HomeManager (HomeManager.java) used for filtering, sorting, upserting, and removing events in the UI |

| - contains the info on the geolocation (latitude and longitude) (if specified by user when making the mood) and whether the post status is public/private status.| |

| - 'Event' also keeps a list of the comments that were made under any single mood event.| |

| - 'Event' also provides getters and setters needed to access and modify any of these properties.| |

## Profile
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store unique username and user information | MoodEvent |
| Manage user preferences | MoodHistory |
| Maintain list of followed users | MoodFollowing |
| Manage user's permission (location, device, etc) | StorageManager |


## MoodHistory
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Maintain a list of past MoodEvents | MoodEvent |
| Sort MoodEvents by date in reverse chronological order | Profile |
| Provide filtering options based on date, emotional state, and keywords | StorageManager |

## MoodFollowing
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store a list of followed participants | Profile |
| Maintain and display recent mood events of followed participants | MoodEvent |
| Provide filtering options for followed mood events | StorageManager |

## MoodMap
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Display a map of mood events with their locations | MoodEvent |
| Filter displayed mood events based on history and following lists | Profile |
| Show mood events within 5 km of the user | MoodFollowing |
|  | LocationService |

## StorageManager
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store and retrieve MoodEvents, Profiles, and MoodHistory | MoodEvent |
| Manage offline data synchronization | Profile |
| Ensure image storage remains within limits | MoodHistory |
|  | MoodFollowing |

## LocationService
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Retrieve the user’s current location | MoodEvent |
| Attach location data to mood events (optional) | MoodMap |
| Filter mood events based on proximity |  |

## MoodPhoto
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Access user's device (gallery, camera) | Profile|
| Store photo to database | StorageManager |
| Show overview of the photo | MoodEvent |

## MoodReason
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Retrieve/store text from textbox | StorageManager |
| Validate text's size | MoodEvent |


