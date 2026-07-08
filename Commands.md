### `!create <channel name>`

Allows a member to create a new event channel. 
The channel will appear in the *Events* category and be auto-sorted by date relative to when they are scheduled.
(e.g., a January 2027 event channel created in 2026 will appear below all channels for events happening in 2026.)

**Requirements**
- Must include a month, day (or date range), and a description.
- Maximum 40 characters.
- Channel name must be unique; cannot be identical to a channel currently in the *Events* category.
- `<channel name>` accepts spaces or hyphens between words.
- If `<channel name>` passes verification but cannot be sorted, it will appear at the bottom of the channels in the *Events* category.
- Month abbreviations are auto-enforced. The bot recognizes the first three letters of each month, and will convert your input to match that.
- Any invalid characters will be stripped out of the channel name before creation, so you might not end up with the exact title you expected.

**Example usage**
```
!create may 4 star wars marathon

or

!create may-4-star-wars-marathon
```

---

### `!rename <old channel name> -> <new channel name>`

Allows a member to rename an existing event channel. 
All posts in that channel will persist, only the name will change.

**Requirements**
- *<old channel name>* must exactly match the name of a channel in the *Events* category.
- *<new channel name>* must follow the requirements outlined in the `!create` command.
- The `->` character must be present in the command.
- Both parameters accept spaces or hyphens between words.

**Example usage**
```
!rename july 4 sound bath -> july 5 hearing test

or

!rename july-4-sound-bath -> july-5-hearing-test
```

---

### `@ParkRanger5000`

@-mentioning the bot will result in it sending a message to the current channel.
The message contains some useful guidance on how to use it.
You can't chat with it though, it's not AI!

Similarly, @-mentioning the ParkRanger role will alert all human Park Rangers, but will also trigger a small help message from the bot.
