# Structure

| Column name | Type                                     | Description                |
| ----------- | ---------------------------------------- | -------------------------- |
| id          | string                                   | UUID (version 4)           |
| characters  | @[UserCharacter](Entity---UserCharacter) | Reference to UserCharacter |
| name        | string                                   | Name of the User           |
| slug        | string                                   | Slug of the Name           |
