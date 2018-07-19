This page describes the stepwise procedure to create Reusable components in SAP UI5.

The whole process can be broken down into two steps:
1. Creating a Reusable component using Fiori library template.
2. Consuming or embedding the library component into your application.

# *STEP 1 - Creating a reusable component*

### 1. Click on the top left menu and select, File > New > Project from template (ctrl+alt+shift+O)
### 2. From the project template wizard, select 'ALL CATEGORIES' in categories filter, and select SAP Fiori Library.
    enter project name as : reusableLibrary1
    enter namespace as :  sap.ui5con.lib
    
click "Finish"
### 3. Create a new folders 'components' and 'util'  at the path src> sap>ui5con>lib>reusablelibrary1>.
   The components folder will be used to add new reusable components.
   The utils folder will be used to add https://github.com/prabhatkiran/reusableLibrary1/blob/master/src/sap/ui5con/lib/reusablelibrary1/util/ComponentHelper.js[componentHelper.js] and https://github.com/prabhatkiran/reusableLibrary1/blob/master/src/sap/ui5con/lib/reusablelibrary1/util/StringUtil.js[stringUtil.js] files

### 4. Now, create a reusable component name 'reusableTable'.
   The component should follow the normal project structure like a standalone application (having a 
   view,controller i18n and models folder, manifest.json and component.js). Refer to the [link](https://github.com/prabhatkiran/reusableLibrary1/tree/master/src/sap/ui5con/lib/reusablelibrary1/components/reusableTable) for accessing the repositiory.

**Please Note** the component.js of respective component is used to create the view using control elements and the binding paths provided from the consumer application using the componentHelper.
The componentHelper is used to replace the binding path names with the actual binded fields from the consumer application by passing the entire xml view as a string.

 # *Step 2: Consuming a reusable component.*

## **Prerequisite** 
A prerequisite to consume any reusable component in your application is to first integrate the reusable library into your application resources.
Please follow the [link](https://github.com/prabhatkiran/reusableLibrary1/wiki/Integrating-reusable-library-into-SAP-UI5-application) for detailed procedure.

## 1. Edit _manifest.json_
Edit the manifest.json file to add the component usage information for the required component to be embedded.
   
    
       {
         "sap.ui5": 
              {
                  "componentUsages": 
                     {
                         "reusableTable":
                            {
                                "name": "sap.ui5con.lib.reusablelibrary1.components.reusableTable"
                             }
                     }
              }
       }



## 2. Edit the _XML view_
Define a component container in your view (link to example). The id is needed to access the component container in the controller coding in the next step. It is important to set the property propagateModel to true as it enables the component to access the models that are set to the view



              <mvc:View controllerName="Sample.reuseConsumer.controller.Object" xmlns="sap.uxap" xmlns:core="sap.ui.core"
	              xmlns:layout="sap.ui.layout" xmlns:m="sap.m" xmlns:f="sap.ui.layout.form" 
                      xmlns:mvc="sap.ui.core.mvc" xmlns:sample="sap.uxap.AnchorBar"
	              height="100%">
	                ...
			<ObjectPageSection id="section1" title="{i18n>xtit.sectionInformation}">
				<subSections>
					<ObjectPageSubSection title="{i18n>xtit.generalDetails}" 
                                             id="generalDetailsSubSection">
						<blocks>
							<core:ComponentContainer id="objectReusableTabel" 
                                                          propagateModel="true"/>
						</blocks>
					</ObjectPageSubSection>
					
				</subSections>
			</ObjectPageSection>
		        ...
           </mvc:View>


   
## 3. Edit the _Controller_
3. Edit controller
The re-use component is initialized in the respective controller for the view we have defined in step 2. The component expects the model paths that shall be bound to the respective ui elements in the parameter componentData. As this parameter cannot be defined in a declarative XML view, the parameter must be filled in the controller. Thus, we initialize the re-use component of the first tab in the onInit() and of the other tabs in the onNavigate() function of the respective controller.

The _initObjectReusableTable() function

gets the component container that has been defined in the XML view in step 2,
creates an instance of the re-use component and provides
the name of the re-use component as defined in the manifest.json in step 1 via the usage parameter,
async parameter = true, because for performance reason, we shall initialize an component asynchronously wherever possible,
and the binding paths via the componentData parameter,
and sets the created component instance to the component container.

Adding the _initObjectReusableTable function to the controller

	



              _initObjectReusableTable: function () {
			var oComponentContainer = this.byId("objectReusableTabel");
			this.getOwnerComponent().createComponent({
				usage: "reusableTable",
				async: true,
				componentData: {
					sEntityPath:"CustomerOrderDetails",
					sPathOrderID: "OrderID",
					sPathOrderDate : "OrderDate",
					sPathOrderDetails : "OrderDetails"
					
				}
			}).then(function (oUIComponent) {
				oComponentContainer.setComponent(oUIComponent);
			});
		}