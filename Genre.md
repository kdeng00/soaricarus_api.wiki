### Retrieve genre metadata  
**URI**: https://icarus-demo.com/api/v1/genre/2  
**Method**: Get  
**Content type**: application/json  
**Authorization**: Bearer ``token``  
**Response body**:  
```Json
{
    "id" : 2,
    "genre" : "Hip-Hop"
}
```
  
### Retrieve all genre metadata
**URI**: https://icarus-demo.com/api/v1/genre  
**Method**: Get  
**Content type**: application/json  
**Authorization**: Bearer ``token``  
**Response body**:  
```Json
[
    {
        "id" : 1,
        "genre" : "Indie"
    },
    {
        "id" : 2,
        "genre" : "Hip-Hop"
    },
    {
        "id" : 3,
        "genre" : "Jazz"
    }
]
```