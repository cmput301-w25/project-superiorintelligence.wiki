# Object-Oriented Analysis (CRC Cards)

## MoodEvent
| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store mood event details (date, time, emotional state, optional trigger, optional social situation) | Profile |
| Provide methods to edit or delete a mood event | MoodHistory |
| Attach optional location data | MoodMap |
|  | StorageManager |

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


