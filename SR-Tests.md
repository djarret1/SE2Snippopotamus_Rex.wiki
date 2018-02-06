# Acceptance Tests

## Adding Code Snippets
Given that the user is on the main screen, when a new code snippet is added to the application, then it should appear in the snippet browser in the location that was specified by the user.

## Deleting Code Snippets
Given that the user is on the main screen, when a code snippet is deleted from the application, then it should no longer appear in the snippet browser.

## Adding a Folder
Given that the user is on the main screen, when a folder is created by the user, then it should appear in the snippet browser in the location that was specified by the user.

## Viewing Code Snippets
Given that the user is on the main screen, when a snippet is clicked by the user, then it should appear in the snippet view pane with all relevant details displayed.

## Editing Code Snippets
Given that the user has selected a snippet and it is loaded in the snippet view pane, when the user makes changes and then clicks save, the changes should be reflected in the snippet when the snippet is viewed again.

## Moving Code Snippets
Given that the user is on the main screen, when a snippet is drug from one folder to another, then the snippet should now appear in the new folder.

## Tagging Code Snippets
Given that the user has clicked the add tag button in the snippet view pane, when the user enters a name for a tag and presses save, the tag name will appear in the tags list of the snippet.

## Filtering Code Snippets By Tag
Given that the user is on the main screen, when a tag filter is selected from the filters list/drop-down, the snippet view pane should update to show only the snippets that are tagged with the selected tag.

## Searching Code Snippets
Given that the user is on the main screen, when the user enters text into the search field, snippets matching their query are displayed.

## Creating An Account on the Server
Given that the user is on the main screen and does not already have an account on the server, when the user clicks the Create Account button, an account creation page is displayed allowing them to create an account on the server.

## Sharing Snippets
Given that the user has an account on the server and the user is viewing their snippets, when they check the Share Snippet box on a snippet, that snippet will be made available for sharing.

## Importing Snippets
Given that the user has an account on the server, and the user is viewing the snippets on the server, when they check the Import Snippet box, that snippet will be available for local use in the Eclipse plugin, and desktop application. 

## Reporting Snippets
Given that the user has an account on the server, and the user is viewing code on the server, when they click the button to report code, they should be prompted to enter a reason for the report, and then a report should be sent to the moderation team.

## Exporting Snippets to Eclipse.
Given that the user has both the desktop application, and Eclipse plugin installed; when they click the button to export the snippet to Eclipse, they should be given a confirmation of success, and the snippet should be available for selection in Eclipse.