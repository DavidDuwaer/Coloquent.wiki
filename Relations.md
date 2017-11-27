## Querying relations
A relation `albums` on `Artist` can be queried just as `Artist` can be, like this:
```typescript
artist.albums()
    .orderBy('name')
    .get()
```