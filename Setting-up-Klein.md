# Setting Up Klein

## Setting up Klein: Clientside Only

It is assumed that you have a web server that is capable of serving HTML, Javascript, and CSS web pages.  For Clientside only setup no database servers are required.  If you do not have such a server and are using a Microsoft Windows computer, instructions on how to set up Klein in a local development environment using the nginx web server are available.  Follow the instructions on setting up the folder structure below first, then go [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein-with-the-Nginx-Local-Server) to set up the rest.

### Folder Structure

Klein is set up to work with the following folder structure:

- `dev`: A folder that will contains all authoring-dependent files.  Within this folder should also be:
     - `config.ini`: the configuration file (see below)
     - `createNewBook.py`: the Python script that creates a new book and sets up appropriate folders for them
     - `TemplateHTML.html`: the HTML template file that is modified by `createNewBook.py` to display the correct book upon creation
     - `devRoot`: A folder containing sub-folders that contain the book authoring files you will be working on.  You will not make new folders here by hand.  This is the `devRoot` folder used by the script `createNewBook.py` to create new book files.  Within this folder must be the following file:
          - `parseToJSON.py`: Turns a md file into a bk file for display
- `bookRoot`: A folder that will contain other folders that contain the processed book files, the HTML files, and their resources, as well as various Klein scripts.  Within this folder should also be:
    - `css`: must contain: 
         - `kleinStyle.css`
    - `scripts`: A folder holding Klein's scripts.  It must include:
         - `answerableComponent.js`
         - `checkForText.js`
         - `kleinCore.js`
         - `math.js`

Now that the folder structure is set up go [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein-with-the-Nginx-Local-Server) to set up Klein with the Nginx local server before configuring the `config.ini` file

### The `config.ini` file

This file must contain the following lines.  It is best to modify the one supplied in this repository:

```
[Paths]
devRoot =  devRootFolder
bookRoot =  bookRootFolder
htmlPath = htmlPath
```

Replace `devRootFolder` with the absolute path to `devRoot`

Replace `bookRootFolder` with the absolute path to `bookRoot`

Replace `htmlPath` with the web address to your server (htmlpath would be http://localhost:5000/bookRoot)

For example, mstachowsky uses the web address `https://www.eng.uwaterloo.ca/~mstachow/books/`.  Then, a specific book's address might be: `https://www.eng.uwaterloo.ca/~mstachow/books/specificBook/res/specificBook.html`.  The `createNewBooks.py` file automatically adds the last part upon book creation. 

## Setting up Klein: Server stuff

This is highly experimental and will be updated later.