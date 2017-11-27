The usage example below, of which the class definitions of `Teacher`, `Student`, `School` and `Address` are not shown, shows how Coloquent is used to

1. Build an HTTP request to retrieve an assembly of models
1. Retrieve full-fledged interrelated models from Coloquent's response

```typescript
Teacher
    .where('gender', 'm')           // sets a filter
    .with('students')               // eager loads related models
    .with('schools.address')        // eager loads directly and indirectly related models
    .get()                          // submits the HTTP request, returns an ES6 Promise
    .then(function (response: PluralResponse) {
        let teachers = response.getData();
        foreach (let teacher of teachers) {
            let students = teacher.getStudents();
            let schools = teacher.getSchools();
            foreach (let school of schools) {
                let address = school.getAddress();
            }
        }
    });
```

Each aspect of this example and more is elaborated in the following subsections

## Subsections

1. [Retrieving](https://github.com/DavidDuwaer/Coloquent/wiki/Retrieving)
1. [Creating and saving](https://github.com/DavidDuwaer/Coloquent/wiki/Creating-and-saving)
1. [Deleting](https://github.com/DavidDuwaer/Coloquent/wiki/Deleting)
1. [Relations](https://github.com/DavidDuwaer/Coloquent/wiki/Relations)