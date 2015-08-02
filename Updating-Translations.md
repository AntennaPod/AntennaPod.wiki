# Install the Transifex Client
```
pip install transifex-client
```

# Create .transifexrc
Perhaps the best way to do this is to run ```tx init``` in a new directory (unrelated to AntennaPod or it will mess up the .tx/config file). It will prompt you for your Transifex username and password.

# Upload
From the AntennaPod root folder:
```
tx push -s
```

(If you want to push translations too add -t)

# Download
```
tx pull -a
```

# Reference
* http://docs.transifex.com/guides/client