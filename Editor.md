# Using the editors
## Configuring the Editors

The Assignment and Book Editors needed to be accessible through a URL. Therefore, the editors were made into Django projects, so that they were able to have their own URL pattern and HTML template.

This is the structure of both Assignment and Book Editor.

Editor

    |- __pycache__
    |- templates
         |- book_editor_index.html
    |- __init__.py
    |- apps.py
    |- models.py
    |- urls.py
    |- views.py

The only significant files in this Django project are views.py for handling MD file parsing, urls.py for URL pattern initialization, and book_editor_index.html as an HTML template. All other files are only present so that Django can recognize bookEditor as a Django project.

The CSS and javascript files for both Editors are in the static folder in Klein under `css` and `scripts`. 

To use the editors, use the URL `http://{your IP address}:5000/(bookEditor or assignmentEditor)` with the web browser (chrome).

## Using the Editors
On startup, there is already a page to edit but more pages can be added by clicking the New Page or Question Button. On the top, there will be a textbox to input the bookName/assignmentName. In that text box input the name that was inputed in createNewBook.py. This needs to be done for the editor to take into account any subfolders that were created when the assignment/book was created for access to any files in the res folder. For example, if `Folder/Subfolder/Bookname` was inputed in createNewBook.py, then `Folder/Subfolder/Bookname` must be in the bookname input of the editor.

Each of Klein's functions has its own button in the menu. Some buttons will do the function immediately like bolding, and others will create a form for the user to input the required information to the submit. Once the contents of the page(s) are printed, copy and paste the contents from the output into the md file of the book or assignment.

The assignment and book editors are different in the sense that the assignment editor has some extra features like question groups, scores, and feedback.

After pressing the printBook button, you will be prompted to enter the filename for the book. After entering the filename, you will be redirected to a preview of the book. You will also be able to access the HTML file for the book. 

If you enter a filename that already exists, you will be warned that if you continue, the past book file will be overwritten by the new book file.

## Media Folder structure for Editors
The image and video features for both Editors have drag-and-drop capabilities enabled, which means that the user only has to drag the image or video over the image or video feature and press the submit button in order to preview the image/video and temporarily save said image/video in the statics folder in Klein.

It is only if the user decides to print the book, that the selected images/videos are transferred to their own resource folder in their books. This allows for better organization of the media and avoids overwriting of images/videos with duplicate names.

This is the structure of the book folder after the user decides to print the book.

book_dev

      |- book.html
      |- book.bk
      |- book.md
      |- res
           |- images/videos

## Improvements and Issues of Editors

While the editors now have some practical use in the making of book files, there is much to be desired with the capabilities of both Editors. 

The major setback with these editors is the MD file parsing method, used to convert the innerHTML content to readable text.

Here are some of the bugs that are yet to be fixed:
1. Copy and Pasting text into the Editors from an outside source.
2. Formatting text in between images/videos.
3. 