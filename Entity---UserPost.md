# Structure
| Column name  | Type                   | Description                          |
| ------------ | ---------------------- | ------------------------------------ |
| id           | string                 | UUID (version 4)                     |
| user         | @[User](Entity---User) | User reference                       |
| post         | @[Post](Entity---Post) | Post reference                       |
| last_read_at | int                    | Last time the user has read the Post |