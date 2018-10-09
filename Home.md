Twitch Python takes a neat object-oriented approach to accessing the Twitch API.

`pip install twitch-python`

```python
import twitch

helix = twitch.Helix('client-id')

for user, videos in helix.users(['sodapoppin', 'reckful']).videos(first=5):
    for video, comments in videos.comments():
        for comment in comments:
            print(comment.commenter.display_name, comment.message.body)
```