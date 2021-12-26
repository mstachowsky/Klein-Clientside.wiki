NOTE: The first thing you want to do if there is an error, is always look at the nginx error and access log.
They are located in `/opt/homebrew/var/log/nginx`.

# Address already in use
If you get the error message, 
`2021/12/24 13:46:41 [emerg] 2166#0: bind() to 0.0.0.0:5000 failed (48: Address already in use)`

This means that a server is already listening to that port. 

If you are using macOS Monterey, the MacBook already uses that port for its Airplay features. You need to turn it off in order to free the port.

Look at this article if you need more explanation: https://nono.ma/port-5000-used-by-control-center-in-macos

If not, then there could be already another nginx server running on that port. 
1. Go to the Activity monitor, Networks 
2. Search for nginx. 
3. If there is an nginx or several nginx servers that are already running, then force quit those servers.
4. Try restarting nginx by putting `sudo nginx` into the terminal. If the terminal does nothing, THAT’S GOOD! This means your nginx server is running. Check using Step 1, 2, and 3.

# Getting a blank screen 
This means that the html file may not be referencing the url that leads to the .bk file.
1. Go to the directory where your bookName.html file is.
2. Run `vi bookName.html` or whatever the name of your file is.
If at the end of the html file and at the end of the url, it says `bookName\.bk`, you need to remove that `\`.

This is why you needed to remove that `re.escape()` function in createNewBook.py.

You can do that [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-Up-a-Book#macbook).

If not, then the html file may not be referencing the css and the script folders properly.

Put the folders `css` and `scripts` in `/opt/homebrew/Cellar/nginx/1.21.4/Klein-Clientside/Klein/bookRoot`

# No permission to file. 
Go to the directory where the file is stored, and input this in the terminal.
`chmod 755 foldername`



