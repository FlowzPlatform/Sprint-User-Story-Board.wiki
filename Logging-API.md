- API to log data from different application
- All logs should be inserted to ClickHouse database
- API should be created to manage different types of logs from different applications
- Different applications have different format of data to be logged
- Provide endpoint to create schema, so application can create dynamic schema as per its needs
- Following endpoints to be created :
  - create-schema : 
    - create schema dynamically based on input. 
    - Based on given schema-name and its definition, create schema dynamically to Clickhouse Database.  
    - Add logDateTime field by default to the new schema 
    - sample schema for website data as follows :    
        &nbsp;&nbsp;`{`  
	&nbsp;&nbsp;`"schema_name": "website_visit",`  
	&nbsp;&nbsp;`"schema":   
        {`  
				&nbsp;&nbsp;`"ip":"string",`  
				&nbsp;&nbsp;`"location":"string",`  
				&nbsp;&nbsp;`"pagename":"string",`  
				&nbsp;&nbsp;`"referrer":"string",`  
				&nbsp;&nbsp;`"username":"string",`  
				&nbsp;&nbsp;`"session_id":"string",`  
				&nbsp;&nbsp;`"search_text":"string",`  
				&nbsp;&nbsp;`"url":"string"`  
    &nbsp;&nbsp;&nbsp;&nbsp;`}`  
  &nbsp;&nbsp;`}`  
        
    (There can be different type of schema for different application)

  - Insert Data (without schema) :
    