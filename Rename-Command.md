### Commands

## `!rename <old channel name> -> <new channel name>`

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
!rename july-4-sound-bath -> july-5-hearing-test
```