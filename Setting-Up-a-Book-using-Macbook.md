# Overview

Firstly, there are some changes you need to make to the createNewBook.py file in order to create the .bk file successfully. 
1. Remove the re.escape function in line 115. This creates a backslash between the bookName and .bk which we don’t want.
2. Insert numFileUp = 0 in line 100. This is because if you structured the Klein files suggested in the wiki, you don’t need anymore ../ for the file path. If you don’t have the files structured like in the wiki, you would have to change numFileUp accordingly.
3. Change dev/null to /dev/null in line 61. 
4. Insert /devRoot into the parseFileContent in line 61.

Next, set the appropriate paths in the config.ini file (see Setting up Klein for more information) then run the file createNewBook.py using the following syntax:

python3 opt/homebrew/Cellar/nginx/1.21.4/Klein-Clientside/Klein/dev/createNewBook.py bookName

where "bookName" is the name of your new book.