Transifex is used to do translation work for AntennaPod ([project page](https://www.transifex.com/antennapod/antennapod/)). Source strings are uploaded one to two weeks prior to release.

When making changes to the source language (English), please use American spelling.

#Online editing
Just login to Transifex and register as a translator for the project.

#Offline editing
## Install the Transifex Client
```
pip install transifex-client
```

## Create .transifexrc
Perhaps the best way to do this is to run ```tx init``` in a new directory (unrelated to AntennaPod or it will mess up the .tx/config file). It will prompt you for your Transifex username and password.

## Updating Translations
When we update translations we must be careful to follow a specific workflow or else translations could be lost.  Avoid using ```tx push -t``` as that can overwrite the work of the translators.

From the AntennaPod root folder with git in a branch specific to these new translations state:
```
# get the new translations
tx pull -a
# commit the new translations
git commit ...
# push the new translations up to GitHub
git push origin <the branch name>
# Submit a PR for these translations on GitHub

# NOW send any updates to the source files
tx push -s
```

## Reference
* http://docs.transifex.com/guides/client