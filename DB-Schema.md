* DB Models
    * User 

| Name          | type          |
| ------------- |:-------------:| 
| username      | string        |
| password_digest| string        |
| session_token | string        |
    * Calendar

| Name          | type          |
| ------------- |:-------------:| 
| author_id     | integer       |
| date          | date        |

    * Route

| Name          | type          |
| ------------- |:-------------:| 
| title         | string        |
| description   | string        |
| author_id     | integer       |
| calendar_id   | integer       |
| lat           | integer       |
| lon           | integer       |
    * Workout

| Name          | type          |
| ------------- |:-------------:| 
| title         | string        |
| description   | string        |
| author_id     | integer       |
| calendar_id   | integer       |
| time          | integer       |
| dayornight    | string        |
    * Event

| Name          | type          |
| ------------- |:-------------:| 
| title         | string        |
| description   | string        |
| author_id     | integer       |
| calendar_id   | integer       |