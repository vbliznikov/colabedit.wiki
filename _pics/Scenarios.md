# User scenarios

## 1. User starts browsing from the root *(to find something to edit)*
User clicks on explorer menu to navigate to the root of the shared server files tree.
1. Content of the root folder requested and displayed in the left explorer bar. 
1. Breadcrumbs displays the root element marked as *home*.
1. Editor area a is blank with help text "select or create new file to start editing".

* If there are any folders present, user may continue to navigate deeper into folder tree structure by clicking on the folder.
* If there are any files present, user may click on file to start edit session.
* User may create new file/folder by clicking on the toolbar button.
* _User may delete file/folder by clicking on a trash button near item appearing on item hover._

## 1.1 Create new folder *(to create a strcuture)*
User clicks on toolbar button to create new Folder.
Input box appear at the top of the folders with *"Folder Name"* placeholder text. User type text and hint enter. 
New folder should be placed in correct position in folders list sorted alphabetically and scrolled into visible area.

_Advanced: Folder name should be checked against prohibited symbols._
_User may cancel action by pressing Esc._
_If there is a folder with the same name, input stays active, help text indicate error_

Async request is issued to the server to create new folder. *Success* toast displayed on success server operation.
In case there is an server error returned, it indicated with *Error* toast. 

**Possible error handling scenarios**
Possible causes: (server error, communication problem), possible solution: retry operation
* Remove folder from the list
* Mark as an object with error
* Either: Provide a way to retry operation | Refresh parent folder content

## 1.2 Create new file 
