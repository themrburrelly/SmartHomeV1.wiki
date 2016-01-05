# Tutorial
This tutorial is intended as an introduction to working with MongoDB and PyMongo.

**Useful Things**

    $ --journal -> for db less than 2Gb.
    $ --repair  -> repairs database after unexpected close.

> Use the binari folder bin_3.x.x on mac or linux. Insted use the folder bin_2.6.3_ARM on the RaspberryPi 2.

=

**Start the mongo server**

    $ mongod --dbpath ~/Documents/server/data/db

> Use the binari folder bin_3.x.x on mac or linux. Insted use the folder bin_2.6.3_ARM on the RaspberryPi 2.

=

**Importing the library**

    >>> import pymongo 

=

**Making a Connection with MongoClient**  
 
    >>> from pymongo import MongoClient
    >>> client = MongoClient('mongodb://localhost:27017/')

=

**Getting a Database**

    >>> db = client.test_database

=

**Getting a Collection**

A collection is a group of documents stored in MongoDB, and can be thought of as roughly the equivalent of a table in a relational database. 

    >>> collection = db.posts

> An important note about collections (and databases) in MongoDB is that they are created lazily - none of the above commands have actually performed any operations on the MongoDB server. Collections and databases are created when the first document is inserted into them.  

After inserting the first document, the collection has actually been created on the server. We can verify this by listing all of the collections in our database:

    >>> db.collection_names(include_system_collections=False)
    [u'posts']

=

**Documents** 
 
Data in MongoDB is represented (and stored) using JSON-style documents. In PyMongo we use dictionaries to represent documents.  

    >>> import datetime  
    >>> post = {"author": "Mike",   
                "text": "My first blog post!",  
                "tags": ["mongodb", "python", "pymongo"],  
                "date": datetime.datetime.utcnow()}`   

> Note that documents can contain native Python types (like datetime.datetime instances) which will be automatically converted to and from the appropriate BSON types.  

=

**Inserting a Document**  

To insert a document into a collection we can use the insert_one() method:

    >>> post_id = posts.insert_one(post)

=

**Getting a Single Document**

The most basic type of query that can be performed in MongoDB is find_one(). This method returns a single document matching a query (or None if there are no matches). It is useful when you know there is only one matching document, or are only interested in the first match.

* Example 1  

        >>> posts.find_one()  

        {u'date': datetime.datetime(...),  
         u'text': u'My first blog post!',  
         u'_id': ObjectId('...'),  
         u'author': u'Mike',  
         u'tags': [u'mongodb', u'python', u'pymongo']}  

* Example 2  
    
        >>> posts.find_one({"author": "Mike"})  
 
        {u'date': datetime.datetime(...),  
         u'text': u'My first blog post!',  
         u'_id': ObjectId('...'), u'author': u'Mike',  
         u'tags': [u'mongodb', u'python', u'pymongo']}`  

=

**Bulk Inserts**  

In addition to inserting a single document, we can also perform bulk insert operations, by passing a list as the first argument to insert_many().  

    >>> new_posts = [{"author": "Mike", "text": "Another post!", 
                      "tags": ["bulk", "insert"],  
                      "date": datetime.datetime(2009, 11, 12, 11, 14)},   
                     {"author": "Eliot", "title": "MongoDB is fun",   
                      "text": "and pretty easy too!",  
                      "date": datetime.datetime(2009, 11, 10, 10, 45)}] 
    >>> result = posts.insert_many(new_posts)

=

**Querying for More Than One Document**  

To get more than a single document as the result of a query we use the find() method. find() returns a Cursor instance, which allows us to iterate over all matching documents.  

* Example 1   

        >>> for post in posts.find():
        ...   post
  
        {u'date': datetime.datetime(...),  
         u'text': u'My first blog post!',  
         u'_id': ObjectId('...'),  
         u'author': u'Mike',  
         u'tags': [u'mongodb', u'python', u'pymongo']}

        {u'date': datetime.datetime(2009, 11, 12, 11, 14),  
         u'text': u'Another post!',  
         u'_id': ObjectId('...'),  
         u'author': u'Mike', u'tags': [u'bulk', u'insert']}

        {u'date': datetime.datetime(2009, 11, 10, 10, 45),  
         u'text': u'and pretty easy too!',  
         u'_id': ObjectId('...'),  
         u'author': u'Eliot',  
         u'title': u'MongoDB is fun'}

* Example 2  

        >>> for post in posts.find({"author": "Mike"}):
        ...   post
  
        {u'date': datetime.datetime(...),  
         u'text': u'My first blog post!',  
         u'_id': ObjectId('...'),  
         u'author': u'Mike',  
         u'tags': [u'mongodb', u'python', u'pymongo']}  

        {u'date': datetime.datetime(2009, 11, 12, 11, 14),  
         u'text': u'Another post!', u'_id': ObjectId('...'),  
         u'author': u'Mike',  
         u'tags': [u'bulk', u'insert']} 

=

**Counting**  

* Example 1  

        >>> posts.count()
        3

* Example 2  

        >>> posts.find({"author": "Mike"}).count()
        2

=

**Range Queries**  

MongoDB supports many different types of [advanced queries](http://docs.mongodb.org/manual/reference/operator/). Here we use the special "$lt" operator to do a range query, and also call sort() to sort the results by author.  

    >>> d = datetime.datetime(2009, 11, 12, 12)
    >>> for post in posts.find({"date": {"$lt": d}}).sort("author"): 
    ...   print post
    {u'date': datetime.datetime(2009, 11, 10, 10, 45),  
     u'text': u'and pretty easy too!',  
     u'_id': ObjectId('...'),  
     u'author': u'Eliot',  
     u'title': u'MongoDB is fun'}  
 
    {u'date': datetime.datetime(2009, 11, 12, 11, 14),  
     u'text': u'Another post!',  
     u'_id': ObjectId('...'),  
     u'author': u'Mike',  
     u'tags': [u'bulk', u'insert']}  

=

**Indexing**  

To make the above query fast we can add a compound index on "date" and "author". To start, lets use the explain() method to get some information about how the query is being performed without the index:  

    >>> posts.find({"date": {"$lt": d}}).sort("author").explain()["cursor"]  
    u'BasicCursor'
    >>> posts.find({"date": {"$lt": d}}).sort("author").explain()["nscanned"]
    3

We can see that the query is using the BasicCursor and scanning over all 3 documents in the collection. Now let’s add a compound index and look at the same information:  

    >>> from pymongo import ASCENDING, DESCENDING
    >>> posts.create_index([("date", DESCENDING), ("author", ASCENDING)])
    u'date_-1_author_1'
    >>> posts.find({"date": {"$lt": d}}).sort("author").explain()["cursor"] 
    u'BtreeCursor date_-1_author_1'
    >>> posts.find({"date": {"$lt": d}}).sort("author").explain()["nscanned"] 
    2

Now the query is using a BtreeCursor (the index) and only scanning over the 2 matching documents.

=

**For more information**

[PyMongo 3.0.3 Documentation](https://api.mongodb.org/python/current/tutorial.html)

=

**Pymongo for Django**

Installation:

    $ pip install git+https://github.com/django-nonrel/django
    $ pip install git+https://github.com/django-nonrel/djangotoolbox
    $ pip install git+https://github.com/django-nonrel/mongodb-engine

[Django Mongodb Engine](http://django-mongodb-engine.readthedocs.org/en/latest/index.html)