## DELETE /movies/:movieId
### Params
- **movieId:** an id of existing movie.

### Returns
The deleted movie object.

### Example Request
```bash
curl -X DELETE \
  http://example.com/movies/8c5bf4a8-6e50-4b6e-8a4c-a23256a9d20f \
  -H 'cache-control: no-cache'
```

### Example Response
```json
{
   "directorId":"b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
   "duration":120,
   "id":"4fc42ea3-9918-4f69-b27c-a899c5c47af4",
   "release":"Fri Dec 03 1915 00:00:00 GMT+0200 (IST)",
   "title":"Avengers"
}
```