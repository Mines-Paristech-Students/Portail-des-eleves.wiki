## Python environment

Download and install the most recent version of Python from https://www.python.org (3.7 or newer). In Windows, agree when the Python installer asks you to add Python to the PATH. After installation, if you type python from the command line, this should run the version you have just installed.

We'll use venv to create a virtual environment. Set it up:

```
cd path/to/project/Portail-des-eleves/backend
python -m venv venv
```

Then, activate the virtual environment: use `source venv/bin/activate` on Mac or Linux, `venv\Scripts\activate.bat` on Windows. There should be a `(venv)` at the beginning of each line in your command prompt.

Finally, install the dependencies with `pip install -r requirements.txt`.

### Missing dependencies 
Missing dependencies can be installed using `pip install <package>`.


## npm
On the frontend side, all the required dependencies (specified in `package.json`) can be installed with npm.

```bash
cd frontend/
npm install
```

You can then run the app with `npm run start`.

_TODO : how to upgrade packages and/or update `package.json` if more dependencies are needed ?_