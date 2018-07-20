This blog describes the steps on how to integrate SAP UI5 application with a Fiori reusable library.

## Step 1: Edit manifest.json in the consuming application
   Define dependencies and resourceRoots in the manifest.json of your application (link to example )

     
      "sap.ui5": {
           "dependencies": {
	       "libs": {
	           "sap.ui5con.lib.reusablelibrary1": {
		        "minVersion": ""
		   }
	       }
           },
	   "resourceRoots": {
	       "sap.ui5con.lib.reusablelibrary1": "resources/sap/ui5con/lib/reusablelibrary1"
	   }
       }
    }

## Step 2: Edit the neo-app.json
   Define routes in the neo-app.json of your application to enable local testing

     {
          "routes": [
                {
                  "path": "/webapp/resources/sap/ui5con/lib/reusablelibrary",
                  "target":
                     {
                        "type": "application",
                        "name": "sapui5conlibreusablelibrary1"
                      },
                   "description": "Fiori Reuse Library for LBN"
                },
                {
                   "path": "/resources/sap/ui5con/lib/reusablelibrary",
                   "target": 
                      {
                        "type": "application",
                        "name": "sapui5conlibreusablelibrary1"
                      },
                   "description": "Fiori Reuse Library for LBN"
                }
            ]
         }

## Step 3 : Edit the _Run Configurations_
Configure the WebIDE run configuration of your application to enable testing.

1. Go to your run configuration, e.g. flpSandboxMockServer.html.
2. Go to tab Advanced Settings.
3. Select the check box Use my workspace first and save the run configuration.

## Step 4: Edit package.json
Define devDependencies in the package.json of your application 
          

             {
               "devDependencies":
                   {
                      "sapui5con-reusablelibrary1":"latest"
                   }
             }