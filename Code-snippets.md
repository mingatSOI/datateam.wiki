To connect to Azure MI via sqlalchemy:

```
import sqlalchemy
import os

user=''
#Do not use plain text passwords, store as env variable or with cred.py file.
pw =os.environ['']
#Must include port number, instance name connection not supported
serverdb ="soiitdtdw.public.5154227f7796.database.windows.net,3342/<DATABASE NAME HERE>"

#Create engine for ODBC connection
engine = sqlalchemy.create_engine(f"mssql+pyodbc://{user}:{pw}@{serverdb}?driver=ODBC+DRIVER+17+for+SQL+SERVER")
```

To connect to Azure MI via pyodbc:
```
import pyodbc
import os

server = 'soiitdtdw.public.5154227f7796.database.windows.net,3342'
database = ''
username = ''
password = os.environ['']
cnxn = pyodbc.connect('DRIVER='+driver+';SERVER='+server+';DATABASE='+database+';UID='+username+';PWD='+ password)


