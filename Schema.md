Users 

|       Column Name | Data Type | Details    |
|------------------:|-----------|------------|
| id                | integer   | null false |
| username          | string    | null false |
| email             | string    | null false |
| company_name      | string    |            |
| description       | text      |            |
| profile_image_url | string    |            |
| session_token     | string    | null false |
| password_digest   | string    | null false |
| created_at        | datetime  | null false |
| updated_at        | datetime  | null false |

Campaign

| Column Name       | Data Type | Details    |
|-------------------|-----------|------------|
| id                | integer   | null false |
| title             | string    | null false |
| location          | string    | null false |
| short_description | text      |            |
| long_description  | text      |            |
| goal_amount       | integer   | null false |
| duration          | integer   | null false |
| owner_id          | integer   | null false |
| goal_bool         | boolean   | null false |
| video_image_url   | text      |            |
| created_at        | datetime  | null false |
| updated_at        | datetime  |            |

Contributions

| Column Name | Data Type | Details    |
|-------------|-----------|------------|
| id          | integer   | null false |
| amount      | integer   | null false |
| user_id     | integer   | null false |
| campaign_id | integer   | null false |
| created_at  | datetime  | null false |
| updated_at  | datetime  | null false |

Rewards

| Column Name      | Data Type | Details    |
|------------------|-----------|------------|
| id               | integer   | null false |
| campaign_id      | integer   | null false |
| name             | string    | null false |
| description      | text      | null false |
| min_contribution | integer   | null false |
| created_at       | datetime  | null false |
| updated_at       | datetime  | null false |