Get by parameters (HttpPost method)

**api/event/search/**

Request

          {
              "year" : 2016,
              "month" : 5,
              "userIds" : [1,2,4],
          }

Returns 

     [
         {
            "id" : 1,
            "createdOn" : "2016-04-10T14:12:07",
            "state" : 2,
            "eventDate" : "2016-05-10T14:10:00",
            "description" : "Some cool event",
            "responsibleId" : 1,
            "eventTypeId" : null,
            "vacancyId" : null,
            "candidateId" : null
         },
         ...
     ]
        
***

Add (HttpPost method)

**api/event/**

Request

          {
             "eventDate" : "2016-06-10T14:10:00",
             "description" : "Some very cool event",
             "responsibleId" : 1,
             "eventTypeId" : 1,
             "vacancyId" : 2,
             "candidateId" : 3
          }

Returns 

          {
            "id" : 2,
            "createdOn" : "2016-04-10T14:12:07",
            "state" : 2,
            "eventDate" : "2016-06-10T14:10:00",
            "description" : "Some very cool event",
            "responsibleId" : 1,
            "eventTypeId" : 1,
            "vacancyId" : 2,
            "candidateId" : 3
         }

***

Edit (HttpPut method)

**api/event/{eventId}**

Request

         {
            "id" : 2,
            "createdOn" : "2016-04-10T14:12:07",
            "state" : 2,
            "eventDate" : "2016-06-10T14:10:00",
            "description" : "Some very-very cool event",
            "responsibleId" : 1,
            "eventTypeId" : 1,
            "vacancyId" : 2,
            "candidateId" : 3
         }
           

Returns 

           {
            "id" : 2,
            "createdOn" : "2016-04-10T14:12:07",
            "state" : 2,
            "eventDate" : "2016-06-10T14:10:00",
            "description" : "Some very-very cool event",
            "responsibleId" : 1,
            "eventTypeId" : 1,
            "vacancyId" : 2,
            "candidateId" : 3
         }

***

Delete (HttpDelete method)

**api/event/{eventId}**

Returns

**200 OK**

***
