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
!create may-4-star-wars-marathon
```