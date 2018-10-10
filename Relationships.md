![diagram](https://user-images.githubusercontent.com/2125142/46706217-9cbf9600-cc33-11e8-9a2a-7915cb7a79c2.png)

*Unreachable objects are marked with x.*

## Examples
```python
# Twitch API

videos: helix.Videos = helix.user('zarlach').videos()

video, comments = helix.user('zarlach').videos().comments()

comments: v5.Comments = helix.video(112233).comments()
```

```python
# Twitch Chat

def handle_message(message: twitch.chat.Message):
    user: helix.User = message.user()
    print(user.display_name)

twitch.Chat('#reckful', nickname='zarlach', oauth='oauth:xxxxxxx', helix=helix).subscribe(handle_message)
```