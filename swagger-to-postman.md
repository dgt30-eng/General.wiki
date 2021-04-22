To add a use case to Postman, follow these steps:

1) Go to the Swagger UI of the use case and **click on the API link**
   
   <img title="" src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-11-59-48-image.png" alt="" width="402">
2. That link opens a web page, in which the content must be copied into a notepad and saved with the **.json extension**
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-00-03-image.png" title="" alt="" width="406">

3. To import this data into Postman, we must go to ***Import> File> Upload Files*** and select the document with a .json extension. Finally we import the Swagger to Postman by clicking on Import
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-00-42-image.png" title="" alt="" width="406">
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-00-59-image.png" title="" alt="" width="406">

#### BaseURL and Certificates

For it to work correctly, we must do two things: check that the baseURL is correct and select the necessary certificates:

1) To check the baseURL, we must go to ***Collections> imported API name> Variables> baseUrl*** and check in **INITIAL VALUE** and **CURRENT VALUE** to see if address is correct
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-04-06-image.png" title="" alt="" width="482">

2) To select the necessary certificates, we must go to ***File> Settings> Certificates> Add Certificate*** and fill in the fields with the URL of the Host, the port, the corresponding certificate files and a password if needed
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-04-38-image.png" title="" alt="" width="485">
