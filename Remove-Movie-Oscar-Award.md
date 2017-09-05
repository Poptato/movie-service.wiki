## DELETE /movies/:movieId/awards/:oscarId
### Params
- **movieId:** an id of existing movie.
- **oscarId:** an id of existing oscar award.

### Returns
The updated movie object without the removed oscar award.

### Example Request
```bash
curl -X DELETE \
  http://example.com/movies/dbca1b4e-b7c8-4d3d-80a0-2b62b4564d51/awards/8d6ffdb1-0eeb-4b09-a834-f1132ff78748/ \
  -H 'cache-control: no-cache'
```

### Example Response
```json
{
   "awards":[],
   "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
   "duration":120,
   "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
   "release":"Fri Dec 03 1915 00:00:00 GMT+0200 (IST)",
   "title":"Avengers"
}
```