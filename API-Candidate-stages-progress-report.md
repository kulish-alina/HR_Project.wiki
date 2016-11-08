# There are three possible ways to get the statistics:
1. For the **candidates** during all the time of their existing:

          {
              "candidatesIds" : [1,2,3]
          }

2. During the **time interval** for all candidates: 

          {
              "dateFrom" : "2016-04-15T14:12:07",
              "dateTo" : 2016-04-25T14:12:07,
          }

3. For the **candidates** during the **time interval**: 

          {
              "candidatesIds" : [1,2,3]
              "dateFrom" : "2016-04-15T14:12:07",
              "dateTo" : 2016-04-25T14:12:07,
          }

The result of requests will be like this:

       [
          [
             {
              "candidateId" : 1,
              "candidateFirstName" : "Nick",
              "candidateLastName" : "SuperNick",
              "vacancyId" : 1,
              "vacancyTitle" : "NickVacancy",
              "stages" : [
                  {
                      stageId: 1,
                      stageTitle: "Pool",
                      comment: null (or "some comment message"),
                      passDate: 2016-04-17T14:12:07
                  },
                  ...
              ]
          },
          ...
          ]
       ]