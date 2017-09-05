## POST /movies/:movieId/cast/:celebId
### Params
- **movieId:** an id of existing movie.
- **celebId:** an id of existing celebrity.

### Returns
The updated movie object with the new cast member.

### Example Request
```bash
curl -X POST \
  http://localhost:4000/movies/dbca1b4e-b7c8-4d3d-80a0-2b62b4564d51/cast/8d6ffdb1-0eeb-4b09-a834-f1132ff78748/ \
  -H 'cache-control: no-cache'
```

### Example Response
```json
{
   "cast":[
      {
         "awards":[
            {
               "category":"Best Director",
               "celebId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
               "ceremony":"1906-08-08T00:00:00.000Z",
               "id":"122d56bf-5c12-4746-939a-6792abcd333f",
               "movieId":"4fc42ea3-9918-4f69-b27c-a899c5c47af4"
            }
         ],
         "birthday":"1917-09-16T00:00:00.000Z",
         "directed":[
            {
               "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
               "duration":120,
               "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
               "release":"1908-10-25T00:00:00.000Z",
               "title":"Avengers"
            },
            {
               "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
               "duration":120,
               "id":"26682488-eda7-4b97-8cb6-08f71252d5de",
               "release":"1907-12-06T00:00:00.000Z",
               "title":"Avengers 2"
            }
         ],
         "firstName":"Idan",
         "gender":"male",
         "id":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
         "lastName":"Asraf"
      }
   ],
   "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
   "duration":120,
   "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
   "release":"Fri Dec 03 1915 00:00:00 GMT+0200 (IST)",
   "title":"Avengers"
}
```