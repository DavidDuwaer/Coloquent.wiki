## Query building
### Running a query
#### Running a query retrieving multiple objects
The most simple query is to retrieve all objects of a certain kind.
```typescript
Artist.get()
```
Because this is not a database query but an API query, results of multiple objects are always paginated. `Artist.get()` retrieves the first page. Other pages are retrieved like this:
```typescript
Artist.get(3)
```
...which retrieves the third page. The default page size of the underlying API can be overridden; how this is done is explained [here](https://github.com/DavidDuwaer/Coloquent/wiki/Configuration#pagination).

#### Running a query retrieving a single object
A single object can be retrieved either by ID
```typescript
Artist.find(123)
```
Which can also be a string
```typescript
Artist.find('tomaskalnoky')
```
Or a single object is retrieved by taking only the first result of some query
```typescript
Artist.first()
```
### Filtering
A filter can be applied on a property of the object you are trying to retrieve.
```typescript
Artist
    .where('gender', 'm')
    .get()
```

### Sorting
The following query would return the first page of artists ordered by their birthdate in ascending order.
```typescript
Artist
    .orderBy('birthDate', 'asc')
    .get()
```
We can also write `.orderBy('birthDate')`; it would yield the same result as ascending order is the default. To use descending order, write
```typescript
Artist
    .orderBy('birthDate', 'desc')
    .get()
```
### Limiting (not yet released, issue #22)
It could be that you are only interested in the 10 youngest `Artists`. Limit your number of query results by writing
```typescript
Artist
    .orderBy('birthDate', 'desc')
    .limit(10)
    .get()
```
The `limit` clause also works without the `orderBy` clause, of course.

## The response object
From the response object, queried objects can be retrieved like this.
```typescript
Artist
    .get()
    .then(function (PluralResponse response) {
        let artists: Artist[] = response.getData();
    });
```

One can also directly access included models with `getIncluded()` as follows follows
```typescript
Artist
    .get()
    .include('albums')
    .then(function (PluralResponse response) {
        let albums: Album[] = response.getIncluded();
    });
```

Note that `getIncluded()` returns all included models, even when there are multiple includes. So in
```typescript
Artist
    .get()
    .include('albums.songs')
    .then(function (PluralResponse response) {
        let albumsAndSongs: Model[] = response.getIncluded();
    });
```
the array `albumsAndSongs` contains both `Album` and `Song` objects.