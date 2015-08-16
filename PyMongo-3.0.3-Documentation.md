# Tutorial
This tutorial is intended as an introduction to working with MongoDB and PyMongo.

**Start the mongo server**

`mongod --dbpath ~/Documents/server/data/db`  

=

**Importing the library**

`>>> import pymongo`  

=

**Making a Connection with MongoClient**  
 
`>>> from pymongo import MongoClient`  
`>>> client = MongoClient('mongodb://localhost:27017/')`  

=

**Getting a Database**

`>>> db = client.test_database`

=

**Getting a Collection**

A collection is a group of documents stored in MongoDB, and can be thought of as roughly the equivalent of a table in a relational database. 

`>>> collection = db.posts`  

> An important note about collections (and databases) in MongoDB is that they are created lazily - none of the above commands have actually performed any operations on the MongoDB server. Collections and databases are created when the first document is inserted into them.  

After inserting the first document, the collection has actually been created on the server. We can verify this by listing all of the collections in our database:

`>>> db.collection_names(include_system_collections=False)`  
`[u'posts']`

=

**Documents** 
 
Data in MongoDB is represented (and stored) using JSON-style documents. In PyMongo we use dictionaries to represent documents.  

`>>> import datetime`  
`>>> post = {"author": "Mike", "text": "My first blog post!", "tags": ["mongodb", "python", "pymongo"], "date": datetime.datetime.utcnow()}`  

> Note that documents can contain native Python types (like datetime.datetime instances) which will be automatically converted to and from the appropriate BSON types.  

=

**Inserting a Document**  

To insert a document into a collection we can use the insert_one() method:

`>>> posts = db.posts`  
`>>> post_id = posts.insert_one(post)`  

=

**Getting a Single Document**

The most basic type of query that can be performed in MongoDB is find_one(). This method returns a single document matching a query (or None if there are no matches). It is useful when you know there is only one matching document, or are only interested in the first match.

`>>> posts.find_one()`  
`{u'date': datetime.datetime(...), u'text': u'My first blog post!', u'_id': ObjectId('...'), u'author': u'Mike', u'tags': [u'mongodb', u'python', u'pymongo']}`  

`>>> posts.find_one({"author": "Mike"})`  
`{u'date': datetime.datetime(...), u'text': u'My first blog post!', u'_id': ObjectId('...'), u'author': u'Mike', u'tags': [u'mongodb', u'python', u'pymongo']}`  

=

**Bulk Inserts**  

In addition to inserting a single document, we can also perform bulk insert operations, by passing a list as the first argument to insert_many().  

`>>> new_posts = [{"author": "Mike", "text": "Another post!", "tags": ["bulk", "insert"], "date": datetime.datetime(2009, 11, 12, 11, 14)}, {"author": "Eliot", "title": "MongoDB is fun", "text": "and pretty easy too!", "date": datetime.datetime(2009, 11, 10, 10, 45)}]`  
`>>> result = posts.insert_many(new_posts)`

=

**Querying for More Than One Document**  

To get more than a single document as the result of a query we use the find() method. find() returns a Cursor instance, which allows us to iterate over all matching documents.  

* Example 1   

`>>> for post in posts.find():`  
`...   post`  
  
`{u'date': datetime.datetime(...), u'text': u'My first blog post!', u'_id': ObjectId('...'), u'author': u'Mike', u'tags': [u'mongodb', u'python', u'pymongo']}`  
`{u'date': datetime.datetime(2009, 11, 12, 11, 14), u'text': u'Another post!', u'_id': ObjectId('...'), u'author': u'Mike', u'tags': [u'bulk', u'insert']}`  
`{u'date': datetime.datetime(2009, 11, 10, 10, 45), u'text': u'and pretty easy too!', u'_id': ObjectId('...'), u'author': u'Eliot', u'title': u'MongoDB is fun'}`  

* Example 2  

`>>> for post in posts.find({"author": "Mike"}):`  
`...   post`  
  
`{u'date': datetime.datetime(...), u'text': u'My first blog post!', u'_id': ObjectId('...'), u'author': u'Mike', u'tags': [u'mongodb', u'python', u'pymongo']}`  
`{u'date': datetime.datetime(2009, 11, 12, 11, 14), u'text': u'Another post!', u'_id': ObjectId('...'), u'author': u'Mike', u'tags': [u'bulk', u'insert']}`  

=

**For more information**

[PyMongo 3.0.3 Documentation](https://api.mongodb.org/python/current/tutorial.html)