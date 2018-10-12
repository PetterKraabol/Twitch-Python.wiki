`twitch.Chat` uses [RxPY](https://github.com/ReactiveX/RxPY) to deliver messages from Twitch IRC.

```python
# Example
# Use Helix to retrieve user objects from live chat messages

import twitch


def handle_message(message: twitch.chat.Message):
    # print(message.channel, message.sender, message.text)
    user: twitch.helix.User = message.user()


helix = twitch.Helix('client-id', use_cache=True)

twitch.Chat(channel='#reckful', nickname='zarlach', oauth='oauth:xxxxxx', helix=helix).subscribe(handle_message)

```