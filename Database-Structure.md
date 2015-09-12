# DB

**HomeElements**

              {
                 "_id": <ObjectId1>,
                 "date": datetime.datetime.utcnow(),
                 "name": "light",
                 "metadata": 2,
                 "img": "/static/family/img/light.png",
                 "size": "col-sm-2 col-xs-4"
              }

=

**Lights**

              {
                 "_id": <ObjectId2>,
                 "element_id": <ObjectId1>,
                 "pin": 2,
                 "state": 0,
                 "time_log": [datetime.datetime.utcnow(),datetime.datetime.utcnow()]



