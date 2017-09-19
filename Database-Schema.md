# `users`
* `has_many :rooms through: :room_memberships`
* `has_many :channels through: :channel_memberships`
* `has_many :messages`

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
* `has_many :members through: :room_memberships`
* `has_many :messages, as: :context`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|displayname|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

### `room_memberships`
* `add_index :room_memberships, :room_id`
* `add_index :room_memberships, :user_id`
* `add_index :room_memberships, [:room_id, :user_id], unique: true`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed (by itself + with room_id), unique with room_id|
|room_id|integer|not null, indexed (by itself + with user_id), unique with user_id|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `channels`
* `has_many :members through: :channel_memberships`
* `has_many :messages, as: :context`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|channelname|string|not null, indexed, unique|
|displayname|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

### `channel_memberships`
* `add_index :channel_memberships, :channel_id`
* `add_index :channel_memberships, :user_id`
* `add_index :channel_memberships, [:channel_id, :user_id], unique: true`

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed (by itself + with channel_id), unique with channel_id|
|channel_id|integer|not null, indexed (by itself + with user_id), unique with user_id|
|admin|boolean|not null, default: false|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# `messages`
* `belongs_to :user`
* `belongs_to :context, polymorphic: true` [rails-doc](http://guides.rubyonrails.org/association_basics.html#polymorphic-associations)

| column name | data type | details |
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|context|references|polymorphic, indexed|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

NOTES
make sure that you can't join a room twice
possibly make messages polymorphic