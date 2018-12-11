# Database Schema

### `Users`
|**column Name**   |**data Type**   |**details**   |
|---|---|---|
|id|integer   |not null, primary key    |
|username   |string   |not null, unique, indexed   |
|password_digest   |string   |not null   |
|session_token   |string   |not null, unique, indexed   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* index on username, unique: true
* index on session_token, unique: true

### `Images`
|**column Name**   |**data Type**   |**details**   |
|---|---|---|
|id   |integer   |not null, primary key   |
|body   |text   |   |
|user_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* user_id references user
* index on user_id

### `Likes`
|**column Name**   |**data Type**   |**details**   |
|---|---|---|
|id   |integer   |not null, primary key   |
|image_id   |integer   |not null, indexed, foreign key   |
|user_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* user_id references user
* image_id references image
* index on [:user_id, :image_id] witu unique: true

### `comments`
|**column Name**   |**data Type**   |**details**   |
|---|---|---|
|id   |integer   |not null, primary key   |
|body   |text   |not null   |
|image_id   |integer   |not null, indexed, foreign key   |
|user_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* user_id references user
* image_id references image
* index on user_id
* index on image_id

### `follows`
|**column Name**   |**data Type**   |**details**   |
|---|---|---|
|id   |integer   |not null, primary key   |
|user_id   |integer   |not null, indexed, foreign key   |
|follower_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

* user_id references user
* follower_id references user
* index on [:user_id, :image_id] witu unique: true

