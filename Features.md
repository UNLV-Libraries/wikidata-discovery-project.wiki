Features are any distinct aspect of the source code and related objects built for the application and can be thought of as functional units. 
## Runtime SPARQL Filter
**Description**: Allows SPARQL queries stored in the application database to include filters that are dynamically inserted into the stored SPARQL code at runtime, prior to submitting the query to the wikidata service.

**components**: 
 * a table called "discover_filters" that stores the unique name of the filter and the tag used to insert the Wikidata entity code at runtime. Accessed using the admin application.
 * a table called "discover_wdquery" that stores the SPARQL statements. Accessed using the admin application.
 * functions in sparql.py.
 * a series of functions in web_models.py that retrieve SPARQL datasets and present them as objects to Django templates. All functions begin with "get_" .

**Supporting Requirements**: [FR001](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements)
[BR002](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#business-requirements)

## Home Page
**Description:** This page provides a brief introduction to the Discovery tool in the top half of the page. In the bottom half, one or more charts will display statistics about UNLV holdings cataloged in Wikidata, such as the percentage distribution of resources based on entity type: human, collection, corporate body, etc.  

**Components:** 
* Existing Models for each domain
* New saved queries filterable by Subject, Person for the SPARQL Filter feature. 
* Search Feature components
* Others TBD

**Supporting Requirements:** FR015...

## People Discovery Tool
**Description:** This tool is accessed via the People menu item. It performs comprehensive keyword/keyphrase search on "human" Wikidata items within the UNLV SCAA scope. It has dynamic map updating based on search results and the ability to interact with graph nodes to see additional data and to launch new queries by node selection. 

**Components:**
* people & people_filtered functions in views.py
* Search Feature components
* The item function in views.py and the base_item template.
* Graph integration JavaScript methods found in Static and within templates 
* base_people and base_people_filtered in Templates
* Six-image generator-- get_images_humans in web_methods.py

**Supporting Requirements:** [FR003..., FR004, FR006, FR006, FR009](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) 

## Corporate Bodies Discovery Tool
**Description:** This tool is accessed via the Corporate Bodies menu item. It performs comprehensive keyword/keyphrase search on relevant corporate-body Wikidata items within the UNLV SCAA scope. It has dynamic map updating based on search results and the ability to interact with graph nodes to see additional data and to launch new queries by node selection. 

**Components:**
* corpbodies & corpbodies_filtered functions in views.py
* Search Feature components
* The item function in views.py and the base_item template.
* Graph integration JavaScript methods found in Static and within templates 
* base_corpbodies and base_corpbodies_filtered in Templates
* Six-image generator-- get_images_others in web_methods.py

**Supporting Requirements:** [FR003..., FR004, FR006, FR006, FR009](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) 

## Collections Discovery Tool
**Description:** This tool is accessed via the Collections menu item. It performs comprehensive keyword/keyphrase search on collections and manuscripts Wikidata items within the UNLV SCAA scope. It has dynamic map updating based on search results and the ability to interact with graph nodes to see additional data and to launch new queries by node selection. 

**Components:**
* collections & collections_filtered functions in views.py
* Search Feature components
* The item function in views.py and the base_item template.
* Graph integration JavaScript methods found in Static and within templates 
* base_collections and base_collections_filtered in Templates

**Supporting Requirements:** [FR003..., FR004, FR005, FR006, FR007, FR009](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements)

## Oral Histories Discovery Tool
**Description:** This tool is accessed via the Oral Histories menu item. It performs comprehensive keyword/keyphrase search on oral histories associated with Wikidata "human" items within the UNLV SCAA scope. It has dynamic map updating based on search results and the ability to interact with graph nodes to see additional data and to launch new queries by node selection. 

**Components:**
* oralhistories & oralhistories_filtered functions in views.py
* Search Feature components
* The item function in views.py.
* base_oralhistories and base_oralhistories_filtered templates.
* Graph integration JavaScript methods found in Static and within templates 


**Supporting Requirements:** FR003..., FR004, FR005, FR006

## Subjects Discovery Tool
**Description:** The tools returns a master list of main subjects (P921) applied to items in the UNLV scope. This list can be searched, and its elements selected, to create filters of collections and oral histories.

**Components:**

**Supporting Requirements:** [FR004, FR006, FR007](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements)

## Search Feature
**Description:** The Search feature is accessed on every data domain tool page. It performs keyword/keyphrase search on all item labels and descriptions to provides users with an intuitive way to access linked Wikidata entities and their details. Search is initiated by typing, but can subsequently be performed by interacting with graphed search results. The user can select either entity nodes or relationship nodes to re-filter results. Alternately the user can filter by one or more Subjects on the Subjects page by selecting subjects returned from keyword search. The selections are used to loaded the Collections_filtered page with all results available for the selected subjects.

**Components:**
* the SearchForm, NodeSelectForm, RestrictSubjectForm classes in forms.py
* All "_filtered" functions in views.py
* The "process_" form functions in views.py
* All related classes found in models.py that interact with wikidata cached in the database backend.

**Supporting Requirements:** FR003..., FR004, FR014, FR015

## Wikidata Caching Service
**Description**:This internal application service caches wikidata in the application database about People, Corporate Bodies, Collections, Oral Histories, and Subjects. Only slowly changing data is cached, and the cache is updated nightly. This improves application performance and reduces the load on the Wikidata SPARQL endpoint. However, some queries are sent in real-time to the endpoint based on user workflows.

**Components**: 
* All "cache_" functions in db.py.
* All related classes found in models.py

**Supporting Requirements**: TR001

## Exception Handler/Logger
**Description:**

**Components:**

**Supporting Requirements:** TR003

## Graph Visualizer
**Description:** The graph visualizer shows graphed links between related entities. The links should correspond to one or more Wikidata properties, which the user selects in the interface before loading the graph view. For each discovery tool, there is a default property used to show links automatically after search results in a given tool are returned. However, the user can select one more other relationship properties to use in the graph. The properties provided depend on the given tool.

**Components:**

**Supporting Requirements:** [FR003...](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) [TR002](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#technical-requirements)

## Knowledge Panel
**Description:** this will be a separate tab that can also be called from other tabs, e.g., Subjects. the top half of the panel will show all resources related to a given subject(s) **inside** UNLV's scope selected by the user. The bottom half will allow the user to query Wikidata **outside** of UNLV's scope to look for works (and possibly other resources) related to the selected subject(s). 

**Components:**

**Supporting Requirements:**

## Map Visualizer
**Description:**

**Components:**

**Supporting Requirements:**

## Query History List
**Description:**

**Components:**

**Supporting Requirements:**

## Data Download Tool
**Description:**

**Components:**

**Supporting Requirements:**
