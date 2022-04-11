# Overview

## MacBook

Firstly, there are some changes you need to make to the createNewBook.py file in order to create the .bk file successfully. 
1. Remove the `re.escape()` function in line 115. This creates a backslash between the "bookName" and ".bk" which we don’t want.
2. Insert `numFileUp = 0` in line 100. This is because if you structured the Klein files suggested in the wiki, you don’t need anymore ../ for the file path. If you don’t have the files structured like in the wiki, you would have to change numFileUp accordingly.
3. Change dev/null to `/dev/null` in line 61. 
4. Insert `/devRoot` into the parseFileContent in line 61.

Next, set the appropriate paths in the config.ini file (see Setting up Klein for more information) then run the file createNewBook.py using the following syntax:

`python3 opt/homebrew/Cellar/nginx/1.21.4/Klein-Clientside/Klein/dev/createNewBook.py bookName`

where "bookName" is the name of your new book.

## Windows

Usually you should not be doing all of the steps required to set up a book manually.  Instead, you should set the appropriate paths in the `config.ini` file (see [[Setting up Klein]] for more information) then run the file `createNewBook.py` using the following syntax:

`python createNewBook.py bookName`

where "bookName" is the name of your new book.

## Ubuntu
In the server computer, all the functions above are handled in the Assignment/Book Editors.

***

Note: "bookName" can also be a path to a book like `Folder/SubFolder/Bookname`. This will create a folder named "Folder" and a folder named "SubFolder" in "Folder", in which the book "Bookname" will be created.

When that script is run, the following will happen:

1. Three new folders are created.  They are `devRoot/bookName_dev`, `bookRoot/bookName`, and `bookRoot/bookName/res`
2. A markdown file "bookName.md" is placed into the `devRoot/bookName_dev` folder.  This is where you do your authoring.
3. A parsing file, called `parse.bat` (Windows) or `parse.sh` (Linux) is placed into the `devRoot/bookName_dev` folder.  This is the file you run to process and move the book file once you are done authoring
4. An HTML file, "bookName.html", is created and placed into the `bookRoot/bookName` folder.  This HTML file is fully set up to display your book to students and may be linked to directly once the appropriate `parse` script has been run

### Parsing

Once you are done authoring, run the `parse` script that has been created for you.  This automatically calls the `parseToJSON.py` file, which turns your Markdown into a JSON file that can be read and displayed by Klein, and then moves the resulting file (called a "book", with extension `.bk`) into the `bookRoot/bookName` folder, assuming that parsing is successful.  If parsing fails, an error message will be displayed to the console.  The most common reason for parsing to fail is forgetting to end an environment.

### The `res` folder

The `res` folder holds all resource files, including images and videos, for your book.  Anything you wish to display must go here

## Optional: Define variables

The file that is created for you has two environments created automatically: The Book environment that holds the pages, and a single blank Page environment.  If you want to define variables, you must include a variables environment at the beginning of the file, before the Book environment. See [[this page|variables]] for more information on how to set up and work with variables.

## The !Book Directive

**Syntax**: `!Book bookName`

**Ending Tag:** `!endBook`

The text string "bookName" may contain spaces and special characters.  It is displayed at the top of a Book and is not optional.

## The !Page Directive

**Syntax**: `!Page pageName`

**Ending Tag:** `!endPage`

The text string "pageName" may contain spaces and special characters. It is best to keep it short, since it will be displayed on a side bar of limited width.  It is optional.  If your page does not have a name then it will be assigned a numerical page number, starting at 1 and incrementing each time a new Page environment is created, even if the other environments have names.

Page environments let you edit the content for a book in a single file.  However, for very long files or files where there will be re-use of content, this is not a good idea.  Instead, it is best to use a Page file and add it via the !addPage directive.

## The `!addPage` directive 

To use this directive, first create a file with the \*.pg file extension, and populate the file as you would a page in a book file.  Inside that file must be a single Page environment, to which you add text. Then in your book file use !addPage [path to page]. 

Note the path to the page is automatically set to the `BOOKS` directory; \Klein-Clientside\serverside\klein\static\BOOKS.

For example let's say we have a markdown file called "test", and a folder called "pages" that contain pages 1 to 3 with the names "page1", "page2", "page3". All of this is within the `BOOKS` directory. The file structures can be seen below.
  ```
  >>test.md
  !Book bookName 

  !addPage pages/page1.pg
  !addPage pages/page2.pg
  !addPage pages/page3.pg 
  ```

  ```
  >>page1.pg
  !Page pageName

    some content

  !endPage
  ```