# Acceptance Tests

## Assumptions
* A snippet will be selected in the application at all times.

## Adding Code Snippets
Given that the user is on the main view, when a new code snippet is added to the application, then it should appear in the snippet view.

Given that the user is on the main view, when they click Add Snippets from Server, they should be shown all the snippets on the server and allowed to select snippets which will be added to their snippets.

## Deleting Code Snippets
Given that the user is on the main view, when a code snippet is deleted from the application, then it should no longer appear in the snippet view.

## Viewing Code Snippets
Given that the user is on the main view, when a snippet is clicked by the user, then it should appear in the snippet view with all relevant details displayed.

## Editing Code Snippets
Given that the user has selected a snippet and it is loaded in the snippet view, when the user makes changes and then clicks save, the changes should be reflected in the snippet when the snippet is viewed again.

## Tagging Code Snippets
Given that the user has clicked the add tag button in the snippet view, when the user enters a name for a tag and presses save, the tag name will appear in the tags list of the snippet.

## Untagging Code Snippets
Given that the user has selected a snippet's tag in the snippet view, when the user clicks the delete tag button, the tag name will no longer appear in the tags list of the snippet.

## Filtering Code Snippets By Tag
Given that the user is on the main view, when a tag filter is selected from the filters list, the snippet view should update to show only the snippets that are tagged with the selected tag.

## Filtering Code Snippets By Tag
Given that the user is on the main view, when no tag filter is selected from the filters list, the all local code snippets should be available.

## Searching Code Snippets
Given that the user is on the main view, when the user enters text into the code-search field, and that text exists within one or more snippets, then snippets matching the query are displayed.

Given that the user is on the main view, when the user enters text into the code-search field, and that text does NOT exist within any snippets, then no snippets are displayed.

## Creating An Account on the Server
Given that the user is on the main view, when the user clicks the Create Account button, an account creation view is displayed allowing them to create an account on the server.

Given that the user has entered all relevant information into the create account view, and the user does not currently have an account, when the user presses the submit button, then an account is created and the user is notified of their success.

Given that the user has NOT entered all relevant information into the create account view, when the user presses the submit button, then they are alerted to enter all relevant information before submitting again.

## Sharing Snippets
Given that the user has an account on the server and the user is viewing their snippets, when they click the Share Snippet button, then the snippet will be made available for sharing.

## Importing Snippets
Given that the user has an account on the server, and the user is viewing the snippets on the server, when they check the Import Snippet box, that snippet will be available for local use in the Eclipse plugin, and desktop application. 



