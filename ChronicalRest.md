# API documentation
All database calls are done by performing a GET or a POST request to the REST api
Possible queries are:
- Get a list of all drugs in the database
- Get a list of all symptoms in the database
- Get a list of all triggers in the database
- Get a patient in the database through firstName and lastName (*must be authenticated*)
- Store a new patient in the database

All calls go to the address: <<server ip>>/Chronic/rest/
This is the **base URL**.

# REST Calls
All rest calls are built in the same way. 
##Example - Get a list of all drugs (other lists are equivalent)
###Request
****URL:**** http://tw06v033.ugent.be/Chronic/rest/DrugService/drugs
****Method:**** GET
****Header 1:**** Content-Type: application/json
****Header 2:**** Authorization: **ASK HOW AUTHORIZATION IS DONE (won't show this here because of security reasons**
****Request Body:**** Empty
###Response
****Response: **** 200 - OK




#Structure
Our API is built upon a structure that works with three different types of classes. For every type of objects that is neccesary, we have an entity. An example of one of these entities is Symptom. These are represented by java classes. These classes are serializable to JSON to store in the mongo database and to retrieve to the javascript end of the client app. 

Another type of classes is the DAO. These classes are responsible to make calls to the database. These are used to retrieve objects and to store objects from/in the database. 
#