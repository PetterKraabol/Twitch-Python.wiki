```python
# Imports

import twitch
import twitch.helix as helix
import twitch.v5 as v5
```

```python
# New Twitch API (Helix)
helix = twitch.Helix(client_id: str,
                     client_secret: str = None,
                     use_cache: bool = False,
                     cache_duration: timedelta = timedelta(minutes=30),
                     rate_limit: int = 30)

# Twitch API v5
v5 = twitch.V5(client_id: str,
               client_secret: str = None,
               rate_limit: int = None,
               use_cache: bool = False,
               cache_duration: timedelta = timedelta(minutes=30))
```

```python
# Users
# https://dev.twitch.tv/docs/api/reference/#get-users

# Get users by name or id. Can be comma separated, lists and tuples.
users: helix.Users = helix.users(445588, ['sodapoppin', 'drdisrespect'], 'b0aty')
user: helix.User = helix.user('zarlach')
```

```python
# Videos
# https://dev.twitch.tv/docs/api/reference/#get-videos

# Get videos by comma separated ids 
videos: helix.Videos = helix.videos([445588, 334466])
videos: helix.Videos = helix.videos(user_id='sodapoppin', first=10)
video: helix.Video = helix.video(445588)

```

```python
# Comments

# Get comments from video ID
comments: v5.Comments = V5.comments(445588)