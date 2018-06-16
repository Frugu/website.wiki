# Structure
| Column name | Type                                   | Description                  |
| ----------- | -------------------------------------- | ---------------------------- |
| id          | string                                 | UUID (version 2)             |
| name        | string                                 | Name of the Post             |
| slug        | string                                 | Slug of the Name             |
| category    | @Category                              | Parent of the Post           |
| user        | @[User](Entity---User)                 | User of the Post             |
| type        | enum:normal,sticky,announcement,global | Type of the Post             |
| created_at  | int                                    | Date of creation of the Post |
| updated_at  | int                                    | Date of update of the Post   |
| deleted_at  | int                                    | Date of deletion of the Post |

## Types
- Normal: Normal post behavior
- Sticky: Post that is fixed on top on every normal posts
- Annoucement: Separated block of the forum category on top of the posts block above each posts pages
- Global: Same as Annoucement but spread in all Categories