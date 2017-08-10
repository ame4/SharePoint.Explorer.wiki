* Download and unpack SharePoint.Explorer.zip (Downloads tab) 
* Create SharePoint WebPart Page (http://server/site/pages/SharePoint.Explorer.aspx) 
* Add and import WebPart (SharePoint\SharePoint.Explorer.dwp) 
* Start VisualStudio (src\SharePoint.Explorer.sln) 
* Edit src\Program.cs 
  * Change const string sharePointLibrary = "http://&lt;server&gt;/&lt;web&gt;/&lt;Documentlibrary&gt;/&lt;folder&gt;"; 
to const string sharePointLibrary = "http://server/site/pages"; 
