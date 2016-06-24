* _get one candidate_ - get request:

   **url:** /api/candidates/[candidate id]

   **response**: [candidate entity] 


* _get several candidates_ - post request:

   **url:** /api/candidates/search

   **data:** [search condition]

   **response**: [pagination response]

* _edit candidate_ - put request: 

   **url:** /api/candidates/[candidate id]

   **data:** [candidate entity]

   **response**: saved [candidate entity]


* _save new candidate_ - post request:

   **url:** /api/candidates/

   **data:** [candidate entity]

   **response**: saved [candidate entity]

data model of candidate in json format (**[candidate entity]**), **example**:
```
{
   "firstName":"Вячеслав", // string, not nullable
   "middleName":"Вукол", //string
   "lastName":"Новиков", //string, not nullable
   "education":"hcomgrgwf aqhgi", //string
   "isMale":true, //boolean
   "birthDate":"1995-06-02T15:17:26.427", //dateTime as string
   "photo": //object
      {
         "imagePath":"2283542129214190775254672",
         "description":"bpcfwza f zttduqwqejmrcdo",
         "id":14,
         "createdOn":"2016-06-02T15:17:43.647","state":2
      },
   "email":"tepwv@zrxkdd.me", //string
   "skype":"skyper.6448", //string
   "positionDesired":"Шеф-повар", //string
   "salaryDesired":1739, //int
   "typeOfEmployment":1, //int, value of typeOfEmoloyment enum
   "practice":"tszvuln rrwgttrvqqiq", //string
   "startExperience":"2010-06-02T15:17:26.427", //dateTime as string
   "description":"Редактор", //string
   "locationId":8, //int, id of referenced location
   "relocationAgreement" : true, //bool
   "relocationPlaces" : [{ //list of cities for each country of relocation agreement
        countryId : 1, //id of relocation agreement country,
        cityId: 1,//id of city in relocation agreement country, can be null
      },
     ...
   ],
   "skillIds":[9], //array of ids, referenced to skills (ints)
   "phoneNumbers": //array of pnoneNumber objects
      [{
         "number":"8196384",
         "id":154,
         "createdOn":"2016-06-02T15:17:43.647",
         "state":2
      }],
   "socialNetworks":[], //array of ids, referenced to socialNetwork (ints)
   "languageSkills":
      [{
         "languageId":1,
         "languageLevel":1,
         "id":1,
         "createdOn":"2016-06-02T15:17:29.307",
         "state":2
      }],
   "vacanciesProgress":[], //array of vacancyProgress objects
   "sources":[], //array of values (ints), referenced to source enum
   "tagIds":[], //array of ids, referenced to tag (ints)
   "files":[], //array of file objects
   "industryId":1, //int, id of referenced to industry
   "id":5, //int
   "createdOn":"2016-06-02T15:17:43.647", //dateTime as string
   "state":2 // int, id of referenced state
}
```

**search condition:**
```
{
   current : [number of need page],
   size: [count of objects in one page],
   [field name] : [field value]
}
```

**pagination response:**
```
{
  page : [number of returned page],
  total: [count of all page],
  size: [count of objects in one page],
  candidates: [array of [candidate entity] in short form]
}
```

**candidate fields for search condition:**
```
  firstName: [string],
  lastName: [string],
  locationIds: [List<int> - ids of locations]
  relocationAgreement: [boolean],
  industryId: [int],
  isMale: [boolean],
  minAge: [int],
  maxAge: [int],
  startExperience : [date],
  minSalary: [int],
  maxSalary: [int],
  currencyId: [int],
  languageSkills: [List<LanguageSkills>{languageId:[int], languageLevel:[int] /*languageLevel can be null*/}],
  position : [string] //candidate.position,
  technologies : [string] // candidate.skills || candidate.tags 
```