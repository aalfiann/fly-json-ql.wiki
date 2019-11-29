Sorry, this documentation Wiki is still on progress. But actualy all features is has been tested in unit tests. You can learn it from there while waiting for this documentation to be done.

---

Welcome to the `fly-json-ql` wiki!

## Table of Contents
- [About](#about)
- [Get Started](#get-started)
- [Structure](#structure)
- [Query](https://github.com/aalfiann/fly-json-ql/wiki/Query)
- [Ouput Format](#output-format)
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

### Structure
Query is using Json stucture so we can call it `JsonQL`. Every query must be inside array, so this will support to run multiple query as parallel in single execution.

Example multiple query
```javascript
var q = [
  {
    select: {
      from:'user',
      where:[
        ['name','==','wawan']
      ]
    }
  },
  {
    select: {
      from:'profile',
      where:[
        ['address','==','jakarta']
      ]
    }
  }
];

jsonql.query(q).exec(function(err,data) {
  console.log(data);
});
``` 
>[Back to top](#table-of-contents)

### API
- [jsonql.query](#jsonqlqueryq)
- [jsonql.exec](#jsonqlexeccallback)
- [jsonql.promise](#jsonqlpromise)

#### jsonql.query(q)
- **q** {array|string|json} - this is a query.

Example using array:
```javascript
var q = [
  {
    select:{
      from:'user'
    }
  }
];
jsonql.query(q);
```

Example using object string:
```javascript
var q = "[{select:{from:'user'}}]";
jsonql.query(q);
```

Example using json string:
```javascript
var q = "[{"select":{"from":"user"}}]";
jsonql.query(q);
```
>[Back to API](#api)

#### jsonql.exec(callback)
- **callback** - Callback will display error or data.

Example:
```javascript
jsonql.query(obj).exec((err,data) => {
  if(err) return console.log(err);
  console.log(data);
});
```
>[Back to API](#api)

#### jsonql.promise()
This will execute query on top promise.

Example:
```javascript
jsonql.query(obj).promise().then(data => {
  console.log(data);
}).catch(error => {
  console.log(error);
});
```
>[Back to API](#api)

>[Back to top](#table-of-contents)

### Output Format
This `fly-json-ql` output format query is  an array, which is describe like this : 
- **status** {bool} : this is the status of query, if query success will return `true`.
- **response** {object} : Will just show your data table in array. For `insert`, `update`, `modify` and `delete` will contains more two nested property name, **data** and **count**. But this will not display if your query is error.
- **error** {object} : this will display only when an error occured.

Example success query insert:
```javascript
[
  { 
    status: true,
    response: {
      data: [
        {
          id: 1,
          name: 'aziz'
        },
        {
          id: 2,
          name: 'tika'
        }
      ]
    }, 
    count: 2
  }
]
```

Example success query select:
```javascript
[
  { 
    status: true,
    response: [
      {
        id: 1,
        name: 'aziz'
      },
      {
        id: 2,
        name: 'tika'
      }
    ]
  }
]
```

Example error query:
```javascript
[
  { 
    status: false,
    error: {
      // Error message will be appear here...
    }
  }
]
```

>[Back to top](#table-of-contents)

### Limitation
- This library is inspired from [jsonql-totaljs](https://github.com/aalfiann/jsonql-totaljs). But the features is not same and the query is quite bit different.

> [Back to top](#table-of-contents)