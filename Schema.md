
-| Users         | Data Type | Details         |
 |---------------|-----------|-----------------|
 | Id            | Integer   | unique, indexed |
 | Username      | String    | unique, indexed |
 | Password      | String    |                 |
 | Session Token | String    |                 |


-| Articles      | Data Type | Details         |
 |---------------|-----------|-----------------|
 | Id            | Integer   | unique, indexed |
 | Title         | String    | unique, indexed |
 | Body          | Text      |                 |
 | Author Id     | Integer   | unique, indexed |


-| Likes      | Data Type | Details               |
 |------------|-----------|-----------------------|
 | Liker Id   | Integer   | References User Id    |
 | Article Id | Integer   | References Article Id |


-| Follows     | Data Type | Details |
 |-------------|-----------|---------|
 | Follower Id | Integer   |         |
 | Followed Id | Integer   |         |