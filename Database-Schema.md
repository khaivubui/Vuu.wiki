# `users`
* has_many :rooms through: :room_memberships
* has_many :channels through: :channel_memberships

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
* has_many :members through: :room_memberships
* has_many :messages, as: :context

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
* has_many :members through: :channel_memberships
* has_many :messages, as: :context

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

# `messages`
* belongs_to :context, polymorphic: true
* `add_index :room_messages, [:context_id, :context_type]`
* `add_index :room_messages, [:context_id, :context_type, :user_id], unique: true`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, uniqueness: { scope: :context}|
|context_type|string|not null, indexed with context_id|
|context_id|integer|not null, indexed with context_type|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

NOTES
make sure that you can't join a room twice
possibly make messages polymorphic