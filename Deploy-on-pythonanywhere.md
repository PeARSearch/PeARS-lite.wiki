# How to deploy PeARS-lite on pythonanywhere

**IMPORTANT: this guide will help you deploy an instance of PeARS-lite on pythonanywhere. Please be aware that depending on your jurisdiction, the public display of snippets may or may not be legal. Inform yourself before making your instance public. The PeARS project declines all responsibility for the public use of its software.**

* Clone the repository in your pythonanywhere space:

```
git clone https://github.com/PeARSearch/PeARS-lite.git  
```

* Create a virtualenv and install requirements:

```
mkvirtualenv --python=/usr/bin/python3.9 PeARS-lite
cd PeARS-lite
workon PeARS-lite
pip install -r requirements.txt
```

* Go the Web App tab and select 'add a new Web app' and follow instructions. If you already have a Web app running, you may need to use a subdomain to host your app, e.g. pearslite-<your username>.pythonanywhere.com. Select 'manual configuration' and python3.9 as options.

* Enter the path to your web app source code. If you installed PeARS-lite in your home directory, it will be something like */home/<your username>/PeARS-lite/.

* Edit your wsgi file. It should be something like:

```
import sys

path = '/home/<your username>/PeARS-lite/'
if path not in sys.path:
    sys.path.append(path)

from app import app as application
```

* A couple of changes will be needed to your *app/__init__.py* file.

* Add the link to your static files.

* Link to your virtualenv.

* We recommend to force https for your app.