Sorry, this documentation Wiki is still on progress. But actualy all features is has been tested in unit tests. You can learn it from there while waiting for this documentation to be done.

---

Welcome to the `fly-json-ql` wiki!

## Table of Contents
- [About](#about)
- [Get Started](#get-started)
- [Query](https://github.com/aalfiann/fly-json-ql/wiki/Query)
- [API](#api)
- [Limitation](#limitation)

### About
`fly-json-ql` is the library to make you easier to do query in json on the fly. JsonQL also will make your query more cleaner and tidy. Because sometimes query using function is making your source code harder to read. This library is inspired from [jsonql-totaljs](https://github.com/aalfiann/jsonql-totaljs).

> [Back to top](#table-of-contents)

### Get Started

#### Install using NPM
```bash
$ npm install fly-json-ql
```

#### Usage
```javascript
const FlyJsonQL = require('fly-json-ql');
const jsonql = new FlyJsonQL();

// example data
var data1 = [
    {user_id:1,name:'budi',age:10},
    {user_id:5,name:'wawan',age:20},
    {user_id:3,name:'tono',age:30}
];

// simple select query
var q = [
    {
        select:{
            fields:['user_id','name','age'],
            from:data1,
            where: [
                ['name','==','wawan']
            ]
        }
    }
];

// with callback
jsonql.query(q).exec(function(err, data) {
    console.log(data);
});

// or with promise
jsonql.query(q).promise().then(data => {
    console.log(data);
});
```

> [Back to top](#table-of-contents)

### Limitation
- This library is inspired from [jsonql-totaljs](https://github.com/aalfiann/jsonql-totaljs). But the features is not same and the query is quiet bit different.

> [Back to top](#table-of-contents)