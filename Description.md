# Installation
* Download and unpack SharePoint.Explorer.zip (Downloads tab) 
* Create SharePoint WebPart Page (http://server/site/pages/SharePoint.Explorer.aspx) 
* Add and import WebPart (SharePoint\SharePoint.Explorer.dwp) 
* Start VisualStudio (src\SharePoint.Explorer.sln) 
* Edit src\Program.cs 
  * Change const string sharePointLibrary = "http://&lt;server&gt;/&lt;web&gt;/&lt;Documentlibrary&gt;/&lt;folder&gt;" to const string sharePointLibrary = "http://server/site/pages"; 


# Features
* Navigation in SharePoint sites and lists 
* CRUD operations for ListItems and Folders 
* View, Edit, Delete of documents 
* Move Documents and Folders by drag & drop 
* Client site cache to automatically update of GUI after insert/update/delete operations 
* Configuration 
  * Settings tab 
  * Manage root nodes by context menu and darg & drop
* DeepLink,by location hash, Restore last navigation position on page load (thanks HTML5 LocalStorage API)
