Requirement types are: functional, technical, and business. See the corresponding tables for each. All requirements are coded for traceability. Functional and technical requirements should be written in a form that is logically testable.

## Functional Requirements
| Req Code | Requirement text | Implemented (Y/I/N) |
| -------- | ----- | ----- |
| FR001 | The system should allow administrators to configure the application to filter query scope without changes to source code. For example, create a filter setting to change the organizational scope of all queries from University of Nevada, Las Vegas to Cornell University. | Y |
| FR002 | The system should serialize the results of any given query initiated by the user as JSON or CSV; the system should save such results to a location accessible by the user. | N |
| FR003a | The system should provide a graphed view of search results whenever possible. | I |
| FR003b | The system should apply images for entities whenever possible when creating graphs of application data. | N |
| FR003c | The user should be provided with a list of properties for creating graph representations of data. Candidates are: occupation, field of work, place of burial, parent (mother, father), place of birth. | N |
| FR003d | when the user selects a property node on the graph, the system should be able to return a new result set filtered by the property. | I |
| FR003e | when the user selects an entity node on the graph, the system should provide all available details on that entity (see FR005). | N |
| FR003f | the user should be able to enlarge the graph view. | N | 
| FR004 | The system should provide a search service against textual descriptions of entities loaded in the list views of people, corporate bodies, collections, oral histories, and topics, including the text of label and description entities. | I |
| FR005 | Users should be able to access the details of a given entity provided in the in-scope list of entities for people, corporate bodies, collections, and oral histories. | N |
| FR006 | The system should provide distinct page views for people, corporate bodies, collections, oral histories, and subjects. | I | 
| FR007 | The "main subject" property (P921), presented in "item details" or "subjects" should be used to retrieve only collection and corporate body data. | N |
| FR008a | The user should be presented with a map representation of data when geographic location information is present. | N |
| FR008b | The should should be able to enlarge the map view. | N |
| FR009 | item lists exceeding 20 rows should be paginated and accessed sequentially using a "page links" pattern. | N |
| FR010 | The administrator should be able to configure the "agent" property of the SPARQLWrapper service object using the Django admin application. The property consists of an application identifier, e.g., "PyDiscoverApp/1.0," an application maintainer reference URL, e.g., "https://www.wikidata.org/wiki/User:Aehulet" and a contact email, e.g., "andre.hulet@unlv.edu." | N |
| FR011 | The query filtering configurations required by the application should be accessible and writable via the Django admin application. | I |
| FR012a | In the item details view, properties pointing to known data (e.g., 'oral history at UNLV') should be hyperlinked and allow the system to retrieve that data into a standard view, e.g. Oral Histories. | N |
| FR012b | The system should maintain a configurable table of properties that can be hyperlinked in the item details view. | N |

## Technical Requirements
| Req Code | Requirement text | Implemented (Y/I/N) |
| -------- | ----- | ----- |
| TR001 | The system should support (x) number of simultaneous connections. **NOTE:** requirement requires additional definition. | N |
| TR002 | All javascript libraries should be included as local files whenever possible to ensure acceptable performance, e.g., quick and complete loading of graph imagery in line with specifications for that library. | N |
| TR003 | All unhandled application exceptions should be logged on the server according to organization, error type, procedure in which error occurred, date/time. | I |



## Business Requirements
| Req Code | Requirement text | Implemented (Y/I/N) |
| -------- | ----- | ----- |
| BR001 | The application project should be organized and managed as an open-source project. | I |
| BR002 | An organization should be able to configure the application to work within its scope. | I |
| BR003 | Page styling for the application should follow styling standards for UNLV applications to the degree possible. | N |




