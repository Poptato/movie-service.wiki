## GET /movies
### Returns
A list of movie objects with attached relations data.

### Example Request
```bash
curl -X GET \
  http://example.com/movies \
  -H 'cache-control: no-cache'
```

### Example Response
```json
[
    {
        "awards": [
            {
                "category": "Best, just best",
                "celebId": "1f3793a0-e54d-474c-a9b0-0e3ba1cd0a66",
                "ceremony": "1906-08-08T00:00:00.000Z",
                "id": "d7413242-c51e-48a8-97eb-f4b73b43e125",
                "movieId": "8c5bf4a8-6e50-4b6e-8a4c-a23256a9d20f"
            }
        ],
        "cast": [],
        "director": {
            "birthday": "1918-11-16T00:00:00.000Z",
            "firstName": "Natanel",
            "gender": "male",
            "id": "54b0d91d-8c5f-40cb-83da-152160ba7492",
            "lastName": "Oren"
        },
        "directorId": "54b0d91d-8c5f-40cb-83da-152160ba7492",
        "duration": 120,
        "id": "8c5bf4a8-6e50-4b6e-8a4c-a23256a9d20f",
        "release": "1912-05-30T00:00:00.000Z",
        "title": "Iron Man"
    },
    {
        "awards": [
            {
                "category": "Best Potato",
                "celebId": "54b0d91d-8c5f-40cb-83da-152160ba7492",
                "ceremony": "1906-08-08T00:00:00.000Z",
                "id": "6410731e-2631-40f9-a0f0-93ab98b50529",
                "movieId": "4fc42ea3-9918-4f69-b27c-a899c5c47af4"
            },
            {
                "category": "Best Director",
                "celebId": "b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
                "ceremony": "1906-08-08T00:00:00.000Z",
                "id": "122d56bf-5c12-4746-939a-6792abcd333f",
                "movieId": "4fc42ea3-9918-4f69-b27c-a899c5c47af4"
            }
        ],
        "cast": [],
        "director": {
            "birthday": "1917-09-16T00:00:00.000Z",
            "firstName": "Idan",
            "gender": "male",
            "id": "b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
            "lastName": "Asraf"
        },
        "directorId": "b4ebd9b6-11e0-4a24-b6c8-cf86202aea49",
        "duration": 120,
        "id": "4fc42ea3-9918-4f69-b27c-a899c5c47af4",
        "release": "1908-10-25T00:00:00.000Z",
        "title": "Avengers"
    }
]
```