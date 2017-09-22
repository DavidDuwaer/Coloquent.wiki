## Query building
### Saving
To save a Coloquent model, e.g. an object `artist` of type `Artist`, do
```typescript
artist.save();
```
This query may do two things, based on if `artist` has an ID set prior to calling `save()`
1. If `artist` _has_ an ID set (i.e. `artist.getId()` would not return `null`), then this would yield an HTTP PATCH query. If no `Artist` with the ID is found in the backend, this query would fail.
1. If `artist` _does not have_ an ID set, this query would yield an HTTP POST query, creating a new `Artist` in the backend.

## The response object