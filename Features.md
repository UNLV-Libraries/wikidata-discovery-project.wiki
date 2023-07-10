Features are any distinct aspect of the source code and related objects built for the application and can be thought of as functional units. 
## Runtime SPARQL Filter
**Description**: Allows SPARQL queries stored in the application database to include filters that are dynamically inserted into the stored SPARQL code at runtime, prior to submitting the query to the wikidata service.

**components**: 
 * a table called "discover_filter" that stores the unique name of the filter and the tag used to insert the Wikidata entity code at runtime. Accessed using the admin application.
 * a table called "discover_wdquery" that stores the SPARQL statements. Accessed using the admin application.
 * functions in sparql.py.
 * a series of functions in web_models.py that retrieve SPARQL datasets and present them as objects to Django templates. All functions begin with "get_" .

**Supporting Requirements**: [FR001](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements)
[BR002](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#business-requirements)

## Home Page
**Description:** This page provides an introduction to the Discovery tool in main body of the page. In the right-side panel, one or more charts will display statistics about UNLV holdings cataloged in Wikidata, such as the percentage distribution of resources based on entity type: human, collection, corporate body, etc.  

**Components:** 
* Existing Models for each domain
* New saved queries filterable by Subject, Person for the SPARQL Filter feature. 
* Search Feature components
* Others TBD

**Supporting Requirements:** FR013

## People Discovery Tool
**Description:** This tool is accessed via the People menu item. It performs comprehensive keyword/keyphrase search on "human" Wikidata items within the UNLV SCAA scope. It has dynamic map updating based on search results and the ability to interact with graph nodes to see additional data and to launch new queries by node selection. 

**Components:**
* process_search in views.py
* Search Feature components
* The item function in views.py and the base_item template.
* JavaScript methods found in graph_functions.js the "static" folder 
* base_people and base_people_filtered in the templates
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

## Search Engine
**Description:** The Search engine retrieves wikidata entities in scope and maps the semantic relationships between them using property shared property values. These results are rendered in list and graph form for every search against a Wikiframe application class. Currently, users initiate searches by typing keywords or key phrases that Wikidata uses to scan item labels and item descriptions for matches. Subsequent Once a result set is returned, users can interact with the graph to perform new searches for a given entity or semantic relationship. Alternately the user can filter by one or more Subjects on the "Search by Subjects" page by selecting one or more subjects returned from keyword search. The selections are used to load the Collections_filtered page with all results available for the selected subjects. Processing done with the search engine also keeps the Search History Queue up to date.

A future Wikiframe release will allow users to choose to show subject results on the Corporate Bodies and Oral Histories page as well as Collections.

**Components:**
* web_methods.reduce_search_results
* the forms.SearchForm, forms.NodeSelectForm, and forms.RestrictSubjectForm.
* the process_search function in views.py
* The "process_" form functions in views.py
* All application classes found in models.py, which interact with wikidata cached in the database backend.

**Supporting Requirements:** FR003..., FR004, FR014, FR015

## Wikidata Caching Utility
**Description**:This internal application service caches wikidata in the application database about People, Corporate Bodies, Collections, Oral Histories, and Subjects. The cache is updated nightly. This improves application performance and reduces the load on the Wikidata SPARQL endpoint. The utility may also be run from the "utilities page, accessible by administrators. Note that some queries are sent in real-time to the Wikidata query service based on user workflows.

**Components**: 
* All "cache_" functions in db.py.
* All related classes found in models.py

**Supporting Requirements**: FR004, FR006, TR001, TR004

## Exception Handler/Logger
**Description:**

**Components:**

**Supporting Requirements:** TR003

## Graph Engine
**Description:** The graph engine shows graphed links between related entities returned from a search. The links should correspond to one or more Wikidata properties, which the user selects in the interface before loading the graph view. For each discovery tool, there is a default property used to show links automatically after search results in a given tool are returned. However, the user can select one more other relationship properties to use in the graph. The properties provided depend on the given tool.

**Components:**
 - graph.py
 - The Vis.js external library
 - graph_functions.js
 - on-page JavaScript for rendering graph node property tooltips.

**Supporting Requirements:** [FR003...](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) [TR002](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#technical-requirements)

## Knowledge Panel
**Description:** this will be a separate tab that can also be called from other tabs, e.g., Subjects. the top half of the panel will show all resources related to a given subject(s) **inside** UNLV's scope selected by the user. The bottom half will allow the user to query Wikidata **outside** of UNLV's scope to look for works (and possibly other resources) related to the selected subject(s). 

**Components:**

**Supporting Requirements:**

## Map Visualizer
**Description:**

**Components:**

**Supporting Requirements:**

## Search History Queue
**Description:** The history queue keeps track of the three most recent searches the user has performed. Users access their history in the select box control underneath the keyword search bar. Once a historical search is reloaded, it becomes the most recent search and shows in the top of the search queue.

**Components:** Django session object; forms.py, queue_mgr.py, views.py.init_session

**Supporting Requirements:** FR014.

## Data Download Tool
**Description:**

**Components:**

**Supporting Requirements:**
