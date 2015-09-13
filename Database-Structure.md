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

**Outputs**

              {
                 "_id": <ObjectId2>,
                 "name": "Main Light",
                 "pin": 2,
                 "state": 0,
                 "time_log": [datetime.datetime.utcnow(),...]
              }

=

**Inputs**

              {
                 "_id": <ObjectId3>,
                 "name": "temperature",
                 "pin": 24,
                 "metadata": 25,
                 "log": [25,24,26,24...]
              }

              {
                 "_id": <ObjectId4>,
                 "name": "humidity",
                 "pin": 24,
                 "metadata": 45,
                 "log": [45,46,47...]
              }

=

