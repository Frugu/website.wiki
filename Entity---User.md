# Structure

| Column name | Type                           | Description           |
| ----------- | ------------------------------ | --------------------- |
| id          | string                         | UUID (version 2)      |
| sso         | @[UserAuth](Entity---UserAuth) | Reference to UserAuth |
| name        | string                         | Name of the User      |
| slug        | string                         | Slug of the Name      |
