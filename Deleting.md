## Deleting a model
You can delete a model, e.g. `artist` of type `Artist`, by writing
```typescript
artist.delete()
```

## The response object (not released yet)
Deleting an object returns a promise, and a `DeleteResponse` is passed to the callback you register on this promise. For example
```typescript
artist
    .delete()
    .then(function(DeleteResponse response) {
        let deleted = response.isSuccess();
    });
```
This is, of course only useful when you are not using a `catch` clause, i.e. when writing
```typescript
artist
    .delete()
    .then(function(DeleteResponse response) {
        // ending up here means the deletion was successful
        let deleted = response.isSuccess(); // will always be true
    })
    .catch(function () {
        // ending up here means the deletion was unsuccessful
    });
```
