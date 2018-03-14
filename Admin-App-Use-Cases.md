# reviewing a flagged snippet, and making it accessible to users again.
**Standard Flow** - Reviewing a flagged snippet, and keeping it.
1. User clicks the [?] button to view a list of snippets 
2. List of snippets clears, and is repopulated with only snippets flagged for review.
3.The user clicks a snippet in the list of flagged snippets.
4. The user reviews the contents of the snippet.
5. The user clicks the [?] button to remove the flag from the snippet.
6. The snippet is returned to the list of publicly available snippets

# reviewing a flagged snippet, and removing it.
**Standard Flow** - Reviewing a flagged snippet, and removing it.
1. User clicks the [?] button to view a list of snippets 
2. List of snippets clears, and is repopulated with only snippets flagged for review.
3.The user clicks a snippet in the list of flagged snippets.
4. The user reviews the contents of the snippet.
5. The user clicks the [?] button to remove the snippet.
6. The snippet is removed from the server, and deleted locally. 

# Banning a flagged snippet[IDK about this one, but it could make a good selling point, as it would make it harder for some homework to be shared]
**Standard Flow** - Banning a flagged snippet.
1. User clicks the [?] button to view a list of snippets 
2. List of snippets clears, and is repopulated with only snippets flagged for review.
3.The user clicks a snippet in the list of flagged snippets.
4. The user reviews the contents of the snippet.
5. The user clicks the [?] button to ban the snippet.
6. The snippet is minified then hashed, the hashcode is then given to the server for comparison with new snippets.
The snippet is then removed from the server, and removed locally.

 # Connecting to the server.
**Standard Flow** - Connecting to the server.
1. User clicks the [?] button to connect to a server.
2. The user is prompted for the server address, and their login credentials. 
3. After the user has entered their credentials the admin app attempts to open a connection to the server.
4. After connection to the server, the app attempts to authenticate with the credentials provided by the user. 
5. The user is informed that they have been successfully connected. 

Alternative Flow - Admin app can't connect to server 
A4. User is informed that a connection couldn't be made to the server, and recommends that they check the address provided, and network connectivity.

Alternative Flow - Invalid credentials 
A5. The user is informed that their credentials have been rejected by the server, the app suggests that they double check their credentials and that the correct server address has been entered. 