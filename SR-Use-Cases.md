# Adding a Code Snippet
**Standard Flow** - Adding a new code snippet to the local collection.
1. User selects add new code snippet on the main view.
2. The add snippet view is opened.
3. The user enters the name of the code snippet.
4. The user enters the author of the code snippet.
5. The user enters (or pastes) the code for their snippet.
6. The user adds any desired notes to the snippet.
7. The user selects a destination folder for the snippet.
8. The user clicks the save snippet button.
9. The add snippet view is closed.
10. The user returns to the main view.

**Alternative Flow** - User does not enter the name of the code snippet.

9. A message box reminds the user to name the code snippet.
10. The user enters the name of the code snippet.
11. Resume SF-8.

**Alternative Flow** - User does not enter an author for the code snippet.

9. A default value of "unknown" will be assigned to the author.
10. Resume SF-9.

**Alternative Flow** - User does not enter any code.

9. A message box reminds the user to enter some code.
10. The user enters the code.
11. Resume SF-8

**Alternative Flow** - User clicks cancel at any time.
* Resume SF-9.