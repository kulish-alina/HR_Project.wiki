Get by candidate (HttpGet method)

**api/event/candidate/1**

Response 

      [
         {
            "id" : 1,
            "createdOn" : "2016-04-10T14:12:07",
            "state" : 2,
            "eventDate" : "2016-04-12T14:10:00",
            "description" : "Some cool event of candidate",
            "responsibleId" : 1,
            "eventTypeId" : null,
            "vacancyId" : null,
            "candidateId" : 1
         }, 
         ...
      ]

***

Get by parameters (HttpPost method)

**api/event/search/**

Request

          {
              "startDate" : "2016-04-10T14:12:07",
              "endDate" : "2016-04-15T14:12:07",
              "userIds" : [1,2,4],
          }

Returns 

     [
         {
            "id" : 1,
            "createdOn" : "2016-04-10T14:12:07",
            "state" : 2,
            "eventDate" : "2016-04-12T14:10:00",
            "description" : "Some cool event",
            "responsibleId" : 1,
            "eventTypeId" : null,
            "vacancyId" : null,
            "candidateId" : null
         },
         ...
     ]
       
You'll probably want to k̶i̶l̶l̶ ̶e̶v̶e̶r̶y̶o̶n̶e̶ ̶h̶e̶r̶e get events for a month, therefore you should set to null "endDate" filed and set "startDate" to first day of the month you want:

Request

          {
              "startDate" : 2016-04-1T14:12:07,
              "endDate" : null,
              "userIds" : [1,2,4],
          }
 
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
