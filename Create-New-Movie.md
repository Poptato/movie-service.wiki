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
   "awards":[],
   "cast":[],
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