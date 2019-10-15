The webweb package is comprised of two main directories, `webweb` which contains the python code, and `client` which contains the javascript and css. 

First, if `webweb/client` exists, run the following to delete it:

  `rm -rf webweb/client`

Then, copy the client files into the python package as follows:

  `cp -r client webweb`

Now, you can install or update using pip.