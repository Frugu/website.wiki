# Structure

| Column name   | Type                   | Description                     |
| ------------- | ---------------------- | ------------------------------- |
| id            | string                 | UUID (version 4)                |
| user          | @[User](Entity---User) | User that loaded that character |
| characterId   | int                    | ID of the Character             |
| characterName | string                 | Name of the Character           |
| main          | bool                   | If the character is main        |
