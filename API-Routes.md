### `POST http://nicebytes.com/api/collections`

#### Summary
Adds a new collection to the user's account. User must be authenticated; `userId` is retrieved from the JWT claims to make the association.

#### Responses
* Unauthenticated requests respond code `403 Forbidden`.
* Authenticated requests that query non-existent records return `404 Not Found`.
* Authenticated requests that query existing records return the UUID of the newly-created `Collections` record as `201 Created`.

#### Database Action
Creates a new `Collections` record that relates to a `Users` record.

#### Body Parameters
| Param                     | Data Type                 | Notes                     |
| ------------------------- | ------------------------- | ------------------------- |
| `name`                    | string                    | Required                  |

#### Example Request
```
{
  "name": "Favorite Thai Food"
}
```

#### Example Success Response
```
{
  "id": "91495ad2-ea0c-42f0-b9e3-a1e0ba80d28a"
}
```

### `DELETE http://nicebytes.com/api/collections/:id`

#### Summary
Deletes a new collection from the user's account. User must be authenticated; `userId` is retrieved from the JWT claims to make the association.

#### Responses
* Unauthenticated requests respond code `403 Forbidden`.
* Authenticated requests that query non-existent records return `404 Not Found`.
* Authenticated requests that query existing records return `204 No Content` upon deleting the `Collections` record.

#### URL Parameters
| Param                     | Data Type                 | Notes                     |
| ------------------------- | ------------------------- | ------------------------- |
| `id`                      | string                    | Required: the UUID of the `Collections` record. |

#### Example Request
```
http://nicebytes.com/api/collections/91495ad2-ea0c-42f0-b9e3-a1e0ba80d28a
```

### `POST http://nicebytes.com/api/collections/spot`

#### Summary
Adds a spot to a user's spot collection. User must be authenticated; `userId` is retrieved from the JWT claims to make the association.

#### Responses
* Unauthenticated requests respond code `403 Forbidden`.
* Authenticated requests that query non-existent records return `404 Not Found`.
* Authenticated requests that query existing records return the UUID of the newly-created `CollectionSpots` record as `201 Created`.

#### Database Action
Creates a new `CollectionSpots` join table record that relates records from `Collections` and `Spots`.

#### Body Parameters
| Param                     | Data Type                 | Notes                     |
| ------------------------- | ------------------------- | ------------------------- |
| `spotId`                  | string                    | Required                  |
| `collectionId`            | string                    | Required                  |

#### Example Request
```
{
  "spotId": "d6459546-0824-43f2-bba3-3ce5034fc25e",
  "collectionId": "89f893bf-6b8a-41b5-9644-a4e7570a27ef"
}
```

#### Example Success Response
```
{
  "collectionSpotId": "91495ad2-ea0c-42f0-b9e3-a1e0ba80d28a"
}
```

### `DELETE http://nicebytes.com/api/collections/spot/:id`

#### Summary
Removes a spot from a user's spot collection. User must be authenticated; `userId` is retrieved from JWT claims to make the association.

#### Responses
* Unauthenticated requests respond code `403 Forbidden`.
* Authenticated requests that query non-existent records return `404 Not Found`.
* Authenticated requests that query existing records return `204 No Content` upon deleting the `CollectionSpots` record.

#### Database Action
Deletes the requested `CollectionSpots` record.

#### URL Parameters
| Param                     | Data Type                 | Notes                     |
| ------------------------- | ------------------------- | ------------------------- |
| `id`                      | string                    | Required: the UUID of the `CollectionSpots` record. |

#### Example Request
```
http://nicebytes.com/api/collections/spot/91495ad2-ea0c-42f0-b9e3-a1e0ba80d28a
```

### `POST http://nicebytes.com/api/spots/review`

#### Summary
Adds a review to a spot that a user has visited. User must be authenticated; `userId` is retrieved from JWT claims to make the association.

#### Responses
* Unauthenticated requests respond code `403 Forbidden`.
* Authenticated requests that query non-existent records return `404 Not Found`.
* Authenticated requests to create a review for a spot that a user has not visited return `400 Bad Request`.
* Authenticated requests that query existing records return the representation of the newly-created `Reviews` record as `201 Created`.

#### Database Action
Creates a new `Reviews` join table record that relates records from `Spots` and `Users`.

#### Body Parameters
| Param                     | Data Type                 | Notes                     |
| ------------------------- | ------------------------- | ------------------------- |
| `spotId`                  | string                    | Required                  |
| `stars`                   | integer                   | Required                  |
| `title`                   | string                    | Required                  |
| `body`                    | string                    | Required                  |

#### Example Request
```
{
  "spotId": "d6459546-0824-43f2-bba3-3ce5034fc25e",
  "stars": 2,
  "title": "The food was soggy.",
  "body": "I ordered a hamburger and the bun was soggy, what a mess!"
}
```

#### Example Success Response
```
{
  "reviewId": "ecc30eda-d97e-48f9-8416-5d68f736f8fd",
  "spotId": "d6459546-0824-43f2-bba3-3ce5034fc25e",
  "stars": 2,
  "title": "The food was soggy.",
  "body": "I ordered a hamburger and the bun was soggy, what a mess!"
}
```