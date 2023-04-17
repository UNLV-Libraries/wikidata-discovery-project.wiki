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

**Supporting Requirements:**

## People Discovery Tool
**Description:**

**Components:**

**Supporting Requirements:** [FR004, FR006, FR006, FR009](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) 

## Corporate Bodies Discovery Tool
**Description:**

**Components:**

**Supporting Requirements:** [FR004, FR006, FR006, FR009](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) 

## Collections & Oral Histories Discovery Tools
**Description:**

**Components:**

**Supporting Requirements:** [FR004, FR005, FR006, FR007, FR009](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements)

## Subjects Discovery Tool
**Description:** The tools returns a master list of main subjects (P921) applied to items in the UNLV scope. This list can be searched, and its elements selected, to create filters of collections and oral histories.

**Components:**

**Supporting Requirements:** [FR004, FR006, FR007](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements)

## Graph Visualizer
**Description:** The graph visualizer should show graphed links between related entities. The links should correspond to one or more Wikidata properties, which the user selects in the interface before loading the graph view. For each discovery tool, there should be a default property used to show links automatically after search results in a given tool are returned. 

**Components:**

**Supporting Requirements:** [FR003a, b, & c](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#functional-requirements) [TR002](https://github.com/UNLV-Libraries/wikidata-discovery-project/wiki/Requirements#technical-requirements)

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
