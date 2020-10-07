# si-iws-builder (IWS Builder)
si-iws-builder is an opensource library to save IBM IWS (IBM Integrated Web Application Server) server definition in text/JSON format. WebService definition in text format brings the following advantages:
* reusable
* traceable
* save creation time
* save time for changes
* ... and much more

# How to create IWSS definition
IWSS (Integrated Web application Server Source) describes services for one server.
```
{
    "server": {
        "name": "SIIIA",
        "port": 16787,
        "userId": "QWSERVICE",
        "version": "*CURRENT",
        "printErrorDetails": false
    },
    "services": [
        {
            "name": "SIROUTER",
            "programObject": "/QSYS.LIB/$(LIBRARY).LIB/SIROUTER.PGM",
            "userId": "*SERVER",
            "detectFieldLengths": true,
            "serviceType": "*REST",
            "host": "localhost",
            "targetNamespace": null,
            "propertiesFile": "/tmp/SIROUTER.propertiesFile",
            "libraryList": "SIIIA:QTEMP",
            "libraryListPosition": "*FIRST",
            "transportMetadata": "REMOTE_ADDR:REMOTE_USER:REQUEST_METHOD:REQUEST_URL:REQUEST_URI:QUERY_STRING:SERVER_NAME:SERVER_PORT",
            "transportHeaders": null,
            "useParamNameAsElementName": false,
            "properties": [
                {
                    "SIROUTER.uri.path.template": null,
                    "SIROUTER.http.request.method": "GET",
                    "SIROUTER.wrap.input.parameters": false,
                    "SIROUTER.wrap.output.parameter": false,
                    "SIROUTER.consumes": "application/json",
                    "SIROUTER.produces": "application/json",
                    "SIROUTER.response.code.parameter": "RESPONSECODE",
                    "SIROUTER.http.headers.parameter": "RESPONSEHEADERS",
                    "SIROUTER.PAYLOADIN.usage": "input",
                    "SIROUTER.PAYLOADOUT.usage": "output",
                    "SIROUTER.RESPONSECODE.usage": "output",
                    "SIROUTER.RESPONSEHEADERS.usage": "output",
                    "responses": {
                        "200": {
                            "description": "Successful operation XXXXXX"
                        },
                        "400": {
                            "description": "yyyyyyy"
                        }
                    }
                }
            ],
            "script": [
                {
                    "description": "Description",
                    "script": "./xxxx.sh"
                }
            ]
        }
    ]
}
```
* Server - Describe new integrated Web services server with the specified name. The name must be unique.
* > Name - x
# How to use IWS Builder
The project was created as a Maven project and can be used with Maven. 

Here are the instructions for use without Maven:

## Use without Maven

1. Download a .jar file
```
curl https://api.github.com/repos/jsranko/si-iws-builder/releases/latest --insecure 
| jq '.assets[].browser_download_url | select(contains("with-"))' 
| xargs -n1 curl --output si-iws-builder-latest.jar --insecure
```
2. Run with the configuration from ifs
```
java -cp si-iws-builder-latest.jar 
     de.sranko_informatik.ibmi.iwsbuilder.App "SIIIA.iws"
```
3. Run with the configuration from QSYS.LIB
```
java -cp si-iws-builder-latest.jar 
     de.sranko_informatik.ibmi.iwsbuilder.App "/QSYS.LIB/SIIIA.LIB/QIWSSSRC.FILE/SIIIA.MBR"
```

# How to debug IWS Builder

1. Debug with the configuration from ifs
```
java -Xdebug 
     -Xrunjdwp:transport=dt_socket,address=8998,server=y 
     -cp si-iws-builder-latest.jar 
     de.sranko_informatik.ibmi.iwsbuilder.App "SIIIA.iws"
```
2. Debug with the configuration from QSYS.LIB
```
java -Xdebug 
     -Xrunjdwp:transport=dt_socket,address=8998,server=y 
     -cp si-iws-builder-latest.jar 
     de.sranko_informatik.ibmi.iwsbuilder.App "/QSYS.LIB/SIIIA.LIB/QIWSSSRC.FILE/SIIIA.MBR"
```


```