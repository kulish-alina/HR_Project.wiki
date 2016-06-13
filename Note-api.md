Get notes of a user (HttpPost method)

**api/note/user/{userId}**


Returns 

         {
            "id" : 1,
            "createdOn" : "2010-04-10T14:12:07",
            "state" : 2,
            "message" : "Don't forget to wash up hands",
            "userId" : 1
         }
        
***

Add (HttpPost method)

**api/note/**

Request

          {
              "message" : "Don't forget to wash up hands",
              "userId" : 1
          }

Returns 

          {
              "id" : 1,
              "createdOn" : "2010-04-10T14:12:07",
              "state" : 2,
              "message" : "Don't forget to wash up hands",
              "userId" : 1
          }

***

Edit (HttpPut method)

**api/note/{noteId}**

Request

           {
               "id" : 1,
               "createdOn" : "2010-04-10T14:12:07",
               "state" : 2,
               "message" : "Don't forget", //was "Don't forget to wash up hands"
               "userId" : 1
           }

Returns 

           {
               "id" : 1,
               "createdOn" : "2010-04-10T14:12:07",
               "state" : 2,
               "message" : "Don't forget",
               "userId" : 1
           }

***

Delete (HttpDelete method)

**api/note/{noteId}**

Returns

**200 OK**

***
