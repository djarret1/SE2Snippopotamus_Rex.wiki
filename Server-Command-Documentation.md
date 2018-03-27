# Server Command Documentation

## Valid Message Format

### Code Snippet

A valid Code Snippet must be sent as an array containing the following information:

1. A username - a string
2. A name - a string
3. A description - a string
4. Some code - a string
5. Any tags  - an array of strings

### Server Commands

1. COMMAND_ADD - Sending this message followed by a valid username and a valid Code Snippet will add the Code Snippet to the server
2. COMMAND_DUMP - Sending this message along with a valid username will send all the Code Snippets to the client. 
3. COMMAND_NEW_USER - Sending this message along with a valid username will add a user to the system.
4. COMMAND_TAG_SNIPPET - Sending this message along with a valid username, a valid snippet name, and a tag will add the tag to the corresponding Code Snippet.
5. COMMAND_UNTAG_SNIPPET - Sending this message along with a valid username, a valid snippet name, and a tag will remove the tag to the corresponding Code Snippet.
6. COMMAND_TERMINATE - Sending this message along with a valid username, sends the terminate command to the server.
