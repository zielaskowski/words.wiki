# WORDS app

Read txt file with word pairs and store in SQlite3 DB.

Work in learn mode (display par of words) or test mode (display word and 4-5 possibilities to choose from)


## to do:
## implement learn mode
## split code classes into logical files
## create class to handle file system (TXT file, DB file, app file)
https://stackoverflow.com/questions/404744/determining-application-path-in-a-python-exe-generated-by-pyinstaller

`import sys,os`

`config_name = 'myapp.cfg'`

`if getattr(sys, 'frozen', False):`

    `application_path = os.path.dirname(sys.executable)`

    `running_mode = 'Frozen/executable'`

`else:`

    `try:`

        `app_full_path = os.path.realpath(__file__)`

        `application_path = os.path.dirname(app_full_path)`

        `running_mode = "Non-interactive (e.g. 'python myapp.py')"`

    `except NameError:`

        `application_path = os.getcwd()`

        `running_mode = 'Interactive'`

`config_full_path = os.path.join(application_path, config_name)`

***

## parse PONS dictionary (www.pl.pons.com)
## work with git
