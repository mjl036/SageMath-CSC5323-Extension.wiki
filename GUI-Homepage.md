# GUI Homepage
## A Mutual Center
The baseline GUI page is the framework for navigating to all other relevant pages. There is no landing page (currently), so the Graph Theory page is what you see first at the moment. The purpose of this page is to allow a modular approach to our page creation, allowing each page and their learning counterparts to be made separately and then put together in a easy to use page.

## Adding new tabs
The page using a table object inheriting QWidget to create the list of tabs. If you want to add a new tab you need to create new tab object, by adding something like "self.<tabName>