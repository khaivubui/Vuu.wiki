# `users`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed|
|displayname|string||
|img_url|string|not null, default: "default_user_pfp.svg"|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `rooms`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|displayname|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `room_memberships`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|room_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `channels`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|channelname|string|not null, indexed, unique|
|displayname|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `channel_memberships`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|channel_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `room_messages`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|room_id|integer|not null, indexed|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `channel_messages`
| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|channel_id|integer|not null, indexed|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|