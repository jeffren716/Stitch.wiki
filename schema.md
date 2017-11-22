# Database Schema

### `users`
|Column Name      |Data Type     |Details                    |
|-----------------|--------------|---------------------------|
|`id`             |integer       |not null, primary key      |
|`username`       |string        |not null, indexed, unique  |
|`profile_picture`|string        |not null                   |
|`password_digest`|string        |not null                   |
|`session_token`  |string        |not null, indexed, unique  |
|`stream_title`   |string        |                           |
|`created_at`     |datetime      |not null                   |
|`updated_at`     |datetime      |not null                   |

### `channels`
|Column Name      |Data Type     |Details                    |
|-----------------|--------------|---------------------------|
|`id`             |integer       |not null, primary key      |
|`name`           |string        |not null, indexed, unique  |
|`created_at`     |datetime      |not null                   |
|`updated_at`     |datetime      |not null                   |

### `follows`
|Column Name      |Data Type     |Details                    |
|-----------------|--------------|---------------------------|
|`id`             |integer       |not null, primary key      |
|`user_id`        |integer       |not null, foreign key, point to a user      |
|`follower_id`    |integer       |not null, foreign key, point to a user      |
|`created_at`     |datetime      |not null                   |
|`updated_at`     |datetime      |not null                   |

### `irc`
|Column Name      |Data Type     |Details                    |
|-----------------|--------------|---------------------------|
|`id`             |integer       |not null, primary key      |
|`user_id`        |integer       |not null, foreign key pointing to user     |
|`created_at`     |datetime      |not null                   |
|`updated_at`     |datetime      |not null                   |