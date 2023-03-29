# March 24, 2023
1. Install the PostGRES database and administrative tools: this is the database the app will use when it's publicly available. It's open source and thus free, and I have some familiarity with it. 

2. Create a Django project for the app: this included Filter record
 - configuring it to work with PostGRES
 - configuring base site files and their locations
 - making a local Git code repository
 - integrating the SPARQLWrapper library
 - writing baseline code to run Darnelle's people query and cache it in in the database
 -  configuring and launching the admin subsite that comes with Django

3. Work in progress:
 - creating the baseline templates that present the web pages. Not much coding inside these yet; just enough to see them work.

I inserted a custom tag in the SPARQL that works like a filter (see below). When the query is called, the app inserts the qcode into the query so that the scope can be changed to a different institution w/o rewriting the app. 

[![filter record image](screen shot of Django admin form)](https://drive.google.com/file/d/12IvGEuX482tcZ-aIaGqeOMQN0MYxJ_o0/view?usp=share_link)

Here's the query, now stored in the database and accessible via the admin app. We can drop as many saved queries as we like into this table and access/run them from inside the web app. 
![SPARQL record image](https://drive.google.com/file/d/1lCSEOeFOOjSccWtIx2b7uWGzrGbqLfbv/view?usp=share_link)
