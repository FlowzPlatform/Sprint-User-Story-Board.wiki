- API to log data from different application
- All logs should be inserted to ClickHouse database
- API should be created to manage different types of logs from different applications
- Different applications have different format of data to be logged
- Provide endpoint to create schema, so application can create dynamic schema as per its needs
- Following endpoints to be created :
  - create-schema : 
    - Create schema dynamically based on input. 
    - Based on given schema-name and its definition, create schema dynamically to Clickhouse Database.  
    - Add following field by default to the new schema
      - logDateTime
      - logType
      - logLevel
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
    - insert data into ClickHouse database for given request
    - consider key as fields of table in database and store respective data
    - avoid schema if given in request
    - sample json request :
      &nbsp;&nbsp;`{`  
	&nbsp;&nbsp;`"schema_name": "website_visit",`  
	&nbsp;&nbsp;`"data":   
        {`  
				&nbsp;&nbsp;`"ip":"172.250.21.12",`  
				&nbsp;&nbsp;`"location":"India",`  
				&nbsp;&nbsp;`"pagename":"search.html",`  
				&nbsp;&nbsp;`"referrer":"index.html",`  
				&nbsp;&nbsp;`"username":"user@web.com",`  
				&nbsp;&nbsp;`"session_id":"c221901202001200",`  
				&nbsp;&nbsp;`"search_text":"magnet",`  
				&nbsp;&nbsp;`"url":"http://website.com/search.html"`  
    &nbsp;&nbsp;&nbsp;&nbsp;`}`  
  &nbsp;&nbsp;`}` 
    
  - Insert Data with Schema :
    - accept data with schema in request
    - if schema doesnt exist, create one. ignore if exist.
    - insert data into created schema
    - sample schema as follows :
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
    &nbsp;&nbsp;&nbsp;&nbsp;`}`,  
	&nbsp;&nbsp;`"data":   
        {`  
				&nbsp;&nbsp;`"ip":"172.250.21.12",`  
				&nbsp;&nbsp;`"location":"India",`  
				&nbsp;&nbsp;`"pagename":"search.html",`  
				&nbsp;&nbsp;`"referrer":"index.html",`  
				&nbsp;&nbsp;`"username":"user@web.com",`  
				&nbsp;&nbsp;`"session_id":"c221901202001200",`  
				&nbsp;&nbsp;`"search_text":"magnet",`  
				&nbsp;&nbsp;`"url":"http://website.com/search.html"`  
    &nbsp;&nbsp;&nbsp;&nbsp;`}`  
  &nbsp;&nbsp;`}`

  - create endpoint to get log for given schema based on logLevel, logType.
