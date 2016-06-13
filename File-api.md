POST
**api/file/**
upload your file here

returns 
`{
    "filePath" : "Uploads/2016/24/2someFile.odt"
    "description" : "some description"
    "size" : 12456
}`

DELETE
**api/file/{fileId}**
delete file

returns 
````{
     "id" : 1 //deleted file id
}````

POST
**api/file/removeGroup**
delete group of files
````
{
[1,2,4] //files which are supposed to be deleted
}````

********returns ********
````{
    [1,2,4] //deleted files ids
}````
