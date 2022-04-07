# Setting Up Klein

## Setting up Klein: Clientside Only

It is assumed that you have a web server that is capable of serving HTML, Javascript, and CSS web pages.  For Clientside only setup no database servers are required.  If you do not have such a server and are using a Microsoft Windows computer, instructions on how to set up Klein in a local development environment using the Nginx web server are available.  Follow the instructions on setting up the folder structure below first, then go [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein-with-the-Nginx-Local-Server) to set up the rest.

### Folder Structure

Klein is set up to work with the following folder structure:

- `dev`: A folder that will contain all authoring-dependent files.  Within this folder should also be:
     - `config.ini`: the configuration file (see below)
     - `createNewBook.py`: the Python script that creates a new book and sets up appropriate folders for them
     - `TemplateHTML.html`: the HTML template file that is modified by `createNewBook.py` to display the correct book upon creation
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

## Setting up Klein: Serverside Only

In order to set up a server in Klein, you would need to first establish a connection between the Django applications and the Nginx server.
This is done by first, installing a gateway interface to communicate with the Nginx server (e.g. an uWSGI server) and then, configuring all servers to connect through either a fixed or temporary IP address.

For more information, please refer to this [article](https://mattsegal.dev/nginx-django-reverse-proxy-config.html) which clearly explains the connection between the Nginx server and Django applications.

There is also this [article](https://medium.com/analytics-vidhya/what-is-wsgi-web-server-gateway-interface-ed2d290449e) that explains what a WSGI server is.

However, it must be said that the current Klein that is installed on the server computer(last accessed on 2021-04-07) is on Ubuntu, and so the steps for installing the Klein server should differ on a different OS.

Furthermore, if you are using a temporary IP address, keep in mind that you will have to change the IP address in the servers accordingly.

Please go here to set up the Nginx server.