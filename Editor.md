# Using the editors
## Configuring the Editors
Keep the HTML, CSS, and javascript files in the same folder. 
Keep that folder in the same folder as bookRoot.

An example of what the folder structure might look like is:
* Folder
  * bookRoot
  * Editor
    * HTML
    * CSS
    * Javascript

To use the editors, open the HTML file with the web browser (chrome).

## Using the Editors
On startup, there is already a page to edit but more pages can be added by clicking the New Page or Question Button. On the top, there will be a textbox to input the bookName/assignmentName. In that text box input the name that was inputed in createNewBook.py. This needs to be done for the editor to take into account any subfolders that were created when the assignment/book was created for access to any files in the res folder. For example, if `Folder/Subfolder/Bookname` was inputed in createNewBook.py, then `Folder/Subfolder/Bookname` must be in the bookname input of the editor.

Each of Klein's functions has its own button in the menu. Some buttons will do the function immediately like bolding, and others will create a form for the user to input the required information to the submit. Once the contents of the page(s) are printed, copy and paste the contents from the output into the md file of the book or assignment.

The assignment and book editors are different in the sense that the assignment editor has some extra features like question groups, scores, and feedback.