## POST /movies/:movieId/awards/:oscarId
### Params
- **movieId:** an id of existing movie.
- **oscarId:** an id of existing oscar award.

### Returns
The updated movie object with the new oscar award.

### Example Request
```bash
curl -X POST \
  http://example.com/movies/dbca1b4e-b7c8-4d3d-80a0-2b62b4564d51/oscar/8d6ffdb1-0eeb-4b09-a834-f1132ff78748/ \
  -H 'cache-control: no-cache'
```

### Example Response
```json
{
   "award":[
      {
         "awarded":{
            "birthday":"1918-11-16T00:00:00.000Z",
            "firstName":"Natanel",
            "gender":"male",
            "id":"54b0d91d-8c5f-40cb-83da-152160ba7492",
            "lastName":"Oren"
         },
         "category":"Best Potato",
         "celebId":"54b0d91d-8c5f-40cb-83da-152160ba7492",
         "ceremony":"1906-08-08T00:00:00.000Z",
         "forMovie":{
            "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
            "duration":120,
            "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
            "release":"1908-10-25T00:00:00.000Z",
            "title":"Avengers"
         },
         "id":"6410731e-2631-40f9-a0f0-93ab98b50529",
         "movieId":"4fc42ea3-9918-4f69-b27c-a899c5c47af4"
      }
   ],
   "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
   "duration":120,
   "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
   "release":"Fri Dec 03 1915 00:00:00 GMT+0200 (IST)",
   "title":"Avengers"
}
```