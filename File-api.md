Upload (HttpPost method)

**api/file/**

Returns 

           {
              "id" : 1,
              "createdOn" : "2010-04-10T14:12:07",
              "state" : 2,
              "filePath" : "Uploads/2016/24/2someFile.odt",
              "description" : "some description",
              "size" : 12456
            }

***

Delete (HttpDelete method)

**api/file/{fileId}**

Returns

            {
                "id" : 1 //deleted file id
            }

***

Delete group of files(HttpPost method)

**api/file/removeGroup**

Request

            {
               [1,2,4] //files which are supposed to be deleted
            }

Returns

            {
                [1,2,4] //deleted files ids
            }

***