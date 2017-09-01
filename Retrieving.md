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
### Filtering
### Sorting
### Limiting

## The response object