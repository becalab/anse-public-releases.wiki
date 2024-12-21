
> 📌 **Reminder**: For `./anse-importer` and `./anse-simulator`, `model=` must use underscore `_` (e.g., `model=hello_world`), hyphen `-`, space or other special characters are not allowed, because postgreSQL schemas and SQLite file names does now allow hyphen or space.

```
REM ./anse-importer  
REM	USAGE:
REM	./ante-importer workspace=<string> model=<string> (db_mode=sqlite/pgsql) (validate=<true/false>) (import_into_db=<true/false>) (overwrite_in_db=<true/false>)
REM
REM	MANDATORY PARAMETERS		
REM
REM		workspace   The filepath for the folder which holds a single model (in the form of one or more .in file(s)) 
REM					to be imported. NOTE: May not include any spaces.
REM					Also: the folder path in which to write the importer logfile.
REM
REM		model		The name to give the imported model, in the destination database.
REM					NOTE: A model name must start with a letter or an underscore; the rest of the model name 
REM					can only contain letters, digits, and underscores (up to
REM					a maximum of 63 characters). No spaces nor other special characters are permitted in the model name
REM
REM	OPTIONAL PARAMETERS
REM
REM		db_mode			 A string value representing whether the model is to be imported into an SQLite
REM				database or in a PostgreSQL database. Acceptable values for this parameter are: 'sqlite' and 'pgsql'
REM						Default setting is 'sqlite'.
REM
REM		validate		A boolean value representing whether or not do do validation on the input file data (default is 'true').
REM
REM		import_into_db	A boolean value representing whether or not to create the input model (ie: import) in the user 
REM				database (default is 'true'). Although it may seem contradictory to run "ANSE_Importer.exe"
REM				 with this parameter turned off, it is useful to do this when a user wants to run import validation 
REM				on some model input files, without actually importing the model (eg. if the user does not have 
REM				the proper RDBMS installed for importing the model, but still wants to validate input files)
REM
REM		overwrite_in_db	When importing/creating model in a database, whether or not to overwrite a pre-existing model 
REM				in the database (if it exists) with the same name as the model being importing (Boolean. Default is 'false') 
REM
REM		autopopulate_universe Whether or not the system should automatically create and populate a "UNIVERSE" spatial
REM				group (and group type) when importing a model into a database. This spatial group includes every ASU defined 
REM				in the model at import time. (Boolean. Default is 'true')
REM				
REM 	presskey_at_finish	Whether or not to prompt the user to press a key when the simulation is completed,
REM				in doing so leaving the console window open until a key is press (Boolean. Default is 'true')
REM
REM
REM	NOTE: The "workspace" parameter should not contain any spaces, and we recommend using hyphen to separate words in filename and directories
```