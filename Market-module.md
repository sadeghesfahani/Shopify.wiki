# Intro
market.py module is the core part to handle ecommerce business model and bound all the entities are related with each other in such a way that avoid single responsibility violate, this module has been built to provide a market abstraction to provide us a tool to obey the open-close principle. this module will give you all the rudimentary functions, methods and data structures to build your custom ecommerce on top of it without considering touch the core and just think of new features by adding new codes on view side. to get the most out of our open source API base ecommerce, React has been chosen to play our frontend role to not only give us ability to modify it easily and freely but also to have a documentary to understand how to use APIs to convey our customers needs.

# market.py

all the rudimentary functions which are going to use frequently regardless of what our purpose is, provided by BaseMarketObjectManager.
the structure of this class is to carry on a targetObject which we are going to use our CRUD operations on and 3 methods that shares in all CRUD systems.

1. orderBy will set the inner text of Django standard order_by() method
2. limitsBy will bring us the ability to create paginations on any arbitrary objects we need to.
3. fetch will set all the conditions that generated base on our need and fetch query set out of our database and pass it through.

