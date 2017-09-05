# Create New Movie
## POST /movies
### Body (application/json)
A Movie information object.

### Returns
The created movie object.

### Example Request
```bash
curl -X POST \
  http://example.com/movies \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: a7422d3a-f68a-7aae-4bbc-b8c6ece43515' \
  -d '{
	"title": "Avengers",
	"duration": 120,
	"release": "Fri Dec 03 1915 00:00:00 GMT+0200 (IST)",
	"directorId": "b4ebd9b6-11e0-4a24-b6c8-cf86202aea49"
}'
```

### Example Response
```json
{
   "awards":[
      {
         "category":"Best Potato",
         "celebId":"54b0d91d-8c5f-40cb-83da-152160ba7492",
         "ceremony":"1906-08-08T00:00:00.000Z",
         "id":"6410731e-2631-40f9-a0f0-93ab98b50529",
         "movieId":"4fc42ea3-9918-4f69-b27c-a899c5c47af4"
      },
      {
         "category":"Best Director",
         "celebId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
         "ceremony":"1906-08-08T00:00:00.000Z",
         "id":"122d56bf-5c12-4746-939a-6792abcd333f",
         "movieId":"4fc42ea3-9918-4f69-b27c-a899c5c47af4"
      }
   ],
   "cast":[

   ],
   "director":{
      "birthday":"1917-09-16T00:00:00.000Z",
      "firstName":"Idan",
      "gender":"male",
      "id":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
      "lastName":"Asraf"
   },
   "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
   "duration":120,
   "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
   "release":"Fri Dec 03 1915 00:00:00 GMT+0200 (IST)",
   "title":"Avengers"
}
```