#Feedback Form and Database Information

##Feedback Form

| Name | Type | Stored Data |
| `name` | `String` | The name of the person inputting feedback |

##Database
The database we are using is a google firebase database. The current set up for the database is to have one collection called `feedback` that stores all our docs. These docs have a hash id generated for them automatically when they are created. In these docs information submitted from the form are stored here.