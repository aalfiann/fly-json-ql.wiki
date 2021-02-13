Query is using the power of [fly-json-odm](https://github.com/aalfiann/fly-json-odm) library. If you want to learn more, you can see in their [documentation](https://github.com/aalfiann/fly-json-odm/wiki).

> [Back to Home](https://github.com/aalfiann/fly-json-ql/wiki/Home)

---

### CRUD function : 
- [select](#select)
- [insert](#insert)
- [update](#update)
- [modify](#modify)
- [delete](#delete)

### Query features :
- [fields](#fields)
- [join](#join)
- [where](#where)
- [between](#between)
- [search](#search)
- [regexp](#regexp)
- [or](#or)
- [orderby](#orderby)
- [take](#take)
- [skip](#skip)
- [paginate](#paginate)
- [distinct](#distinct)

---


### Example Data
For CRUD will be use this example data.

```javascript
var data1 = [
  {user_id:1,name:'budi',age:10},
  {user_id:5,name:'wawan',age:20},
  {user_id:3,name:'tono',age:30}
];
```

### select
Like in RDBMS, `select` is for selecting the data.

Required property for `select` :
- **from** {string} : name of data table.

Example:
```javascript
var query = [
  {
    select:{
      from:'data_user'
    }
  }
];
```
> [Back to CRUD](#crud-function-)

### insert
Like in RDBMS, insert will add new data into the table.

Required property for `insert` :
- **into** {string} : name of data table.
- **values** {array} : object to insert into table.

Example
```javascript
var query = [
  {
    insert:{
      into:data1,
      values:[
        {user_id:7,name:'muhammad',age:17},
        {user_id:8,name:'aziz',age:18},
        {user_id:9,name:'alfian',age:19}
      ]
    }
  }
];
```
> [Back to CRUD](#crud-function-)

### update
Like in RDBMS, update will updating for data but you have to carefully because this will replace all old object with the new object.

Required property for `update` :
- **from** {string} : name of data table.
- **where** {array} : where clause for update.
- **set** {object} : new object for update.
- **key** {string|integer} : update will take a look unique key in field name.

Example:
```javascript
var query = [
  {
    update:{
      from:data1,
      where:[
        ['user_id','==','1']
      ],
      key:'user_id',
      set:{
        user_id:1,
        name:'budi setiawan',
        age:23
      }
    }
  }
];
```
> [Back to CRUD](#crud-function-)

### modify
Modify is similar with update but the difference is, this will replace old object with the new object only.

Required property for `modify` :
- **from** {string} : name of data table.
- **where** {array} : where clause for update.
- **set** {object} : new object for update.
- **key** {string|integer} : modify will take a look unique key in field name.

Example:
```javascript
var query = [
  {
    modify:{
      from:data1,
      where:[
        ['user_id','==','1']
      ],
      key:'user_id',
      set:{
        name:'budi setiawan',
        age:23
      }
    }
  }
];
```
> [Back to CRUD](#crud-function-)

### delete
Like RDBMS, delete will remove the data depend on where clause.
- **from** {string} : name of data table. 
- **where** {array} : where clause for delete.
- **key** {string|integer} : delete will take a look unique key in field name.

Example:
```javascript
var query = [
  {
    delete:{
      from:data1,
      or:[
        {
          where:[
            ['user_id','==','1']
          ]
        },
        {
          where:[
            ['user_id','==','5']
          ]
        }
      ],
      key:'user_id'
    }
  }
];
```
> [Back to CRUD](#crud-function-)

---

### fields
Choose fields to display spesific column database.
- **fields** {array} : name of fields.

Note:
- Only be used in `select` statement.

Example: 
```javascript
var query = [
  {
    select:{
      fields:['name','age'],
      from:data1
    }
  }
];
```

> [Back to Query](#query-features-)

### join
Join mutiple data table.

Required property for `join`:
- **name** {string} : name for joined table.
- **from** {string} : name of data table for join.
- **on** {array} : identifier match fields.


Example Multiple Join:
```javascript
var query = [
  {
    select:{
      from:data1,
      join: [
        {
          name:'data2',
          from: data2,
          on: ['user_id','id']
        }
      ]
    }
  }
];
```

Example Multiple Join Nested:
```javascript
var query = [
  {
    select:{
      from:data1,
      join: [
        {
          name:'data2',
          from: data2,
          on: ['user_id','id'],
          join: [
            {
              name:'data3',
              from: data3,
              on: ['user_id','id'],
              join:[
                {
                  name:'data4',
                  from: data4,
                  on: ['user_id','id']
                }
              ]
            }
          ]
        }
      ],
      nested:['data2','data3','data4']
    }
  }
];
```

Example Multiple Join Nested (another version):
```javascript
var query = [
  {
    select:{
      from:data1,
      join: [
        {
          name:'data2',
          from: data2,
          on: ['user_id','id']
        },
        {
          name:'data3',
          from: data3,
          on: ['user_id','id']
        },
        {
          name:'data4',
          from: data4,
          on: ['user_id','id']
        }
      ],
      nested:['data2','data3','data4']
    }
  }
];
```

> [Back to Query](#query-features-)

### where
Get data by condition `where`.
- **where** {array} : this is a multidimensional array, so you can set multiple where clause.

Array structure for `where` is `['name','operator','value']`.  

**where operators:**  
Here is the comparison operator to use with `[...where]`.  
Example:  
- `['address','jakarta']` - Default is `===`; Case Sensitive.
- `['address','!=','jakarta']` - Case Sensitive
- `['address','like','Jakarta',false]` - Case Insensitive.
- `['address','regex',/solo/]` - Support Regex.

|Name				  |Details     |
|---				  |---         |
|`=` or `==`  |Equality|
|`===`        |Strict Equality|
|`!=`         |Not Equals|
|`!==`        |Strict Not Equals|
|`>`          |Greater than|
|`>=`         |Greater than or equal|
|`<`          |Less than|
|`<=`         |Less than or equal|
|`IN`         |Checks if the value is within an array or object|
|`NOT IN`         |Checks if the value is not within an array or object|
|`NOT`        |Not Equals (same as `!=`)|
|`LIKE`       |Search the value|
|`NOT LIKE`   |Search the value (opposite)|
|`REGEX`      |Regex search|

Example single:
```javascript
var query = [
  {
    select:{
      from:data1,
      where: [
        ['name','==','wawan']
      ]
    }
  }
];
```

Example multiple:
```javascript
var query = [
  {
    select:{
      from:data2,
      where: [
        ['address','like','a'],
        ['address','like','ba']
      ]
    }
  }
];
```

Note:
- Can't be used in `insert` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### between
Creates a filter for finding a value beween two numbers.
- **between** {array} : this is a multidimensional array, so you can set multiple between clause.

Array structure for `between` is `['name','valueA','valueB']`.

Example single:
```javascript
var query = [
  {
    select: {
      from:'data_user',
      between:[
        ['created_at','2019-10-02 00:00:00','2019-10-03 23:59:59']
      ]
    }
  }
];
```

Example multiple:
```javascript
var query = [
  {
    select: {
      from:'data_user',
      between:[
        ['created_at','2019-10-02 00:00:00','2019-10-03 23:59:59'],
        ['activated_at','2019-10-02 00:00:00','2019-10-03 23:59:59']
      ]
    }
  }
];
```

Note:
- Can't be used in `insert` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### search
Create a text search condition. This is ignores case-sensitive.

- **search** {array} : this is a multidimensional array, so you can set multiple search clause.

Array structure for `search` is `['name','value']`.  

Example single:
```javascript
var query = [
  {
    select:{
      from:data2,
      search: [
        ['address','solo']
      ]
    }
  }
];
```

Example multiple:
```javascript
var query = [
  {
    select: {
      from:data1,
      search:[
        ['name','wa'],
        ['age',10]
      ]
    }
  }
];
```

Note:
- Can't be used in `insert` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### regexp
Create a text search condition by regular expression. This is ignores case-sensitive.

- **regexp** {array} : this is a multidimensional array, so you can set multiple regexp clause.

Array structure for `regexp` is `['name','value']`.  

Example single:
```javascript
var query = [
  {
    select: {
      from:data1,
      regexp:[
        ['name',/tono/]
      ]
    }
  }
];
```

Example multiple:
```javascript
var query = [
  {
    select: {
      from:data2,
      regexp:[
        ['email',/a@b.com/],
        ['address',/bandung/]
      ]
    }
  }
];
```

Note:
- Can't be used in `insert` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### or
Creates `or`.

- **or** {array} : or clause is an object.

Example:
```javascript
var query = [
  {
    select: {
      from:data1,
      or:[
        {
          where:[
            ['name','==','budi']
          ]
        },
        {
          where:[
            ['name','==','wawan']
          ]
        }
      ]
    }
  }
];
```

Example mixed conditions:
```javascript
var query = [
  {
    select: {
      from:data1,
      or:[
        {
          between:[
            ['age',20,30]
          ],
        },
        {
          where:[
            ['name','==','tono'],
            ['age','==',30]
          ]
        }
      ]
    }
  }
];
```

Note:
- Can't be used in `insert` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### orderby
This will creates a sorting.

- **orderby** {array} : this is just a single array.

Array structure for `orderby` is `['name','desc']`.
- [`optional`] desc is a boolean.
- Default `desc` value is `false`.

Example orderby ascending:
```javascript
var query = [
  {
    select: {
      from:data1,
      orderby:['age',false]
    }
  }
];
```

Example orderby descending:
```javascript
var query = [
  {
    select: {
      from:data1,
      orderby:['age',true]
    }
  }
];
```

Note:
- Only use in `select` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### take
This will takes a specific number of documents.

- **take** {string|integer} : this value is number.

Example:
```javascript
var query = [
  {
    select: {
      from:data1,
      take:2
    }
  }
];
```

Note:
- Only use in `select` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### skip
This will skip a specific number of documents.

- **skip** {string|integer} : this value is number.

Example:
```javascript
var query = [
  {
    select: {
      from:data1,
      skip:2
    }
  }
];
```

Note:
- Only use in `select` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### paginate
Sets `skip` and `take` automatically according to the arguments. but the arguments can be string or integer.

- **paginate** {array} : this is just a single array.

Array structure for `paginate` is `['page','limit']`.

Example:
```javascript
var query = [
  {
    select: {
      from:data2,
      paginate:['1','2']
    }
  }
];
```

Note:
- Only use in `select` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)

### distinct
Distinct will remove any duplicate data.

- **distinct** {string} : this value is a string of fieldname.

Example distinct for spesific field `name`:
```javascript
var query = [
  {
    select: {
      from:data1,
      distinct:'name'
    }
  }
];
```

Example distinct for all fields:
```javascript
var query = [
  {
    select: {
      from:data1,
      distinct:'' //just leave empty
    }
  }
];
```

Note:
- If you leave empty string then distinct will check all values (very acurate but slower).
- Only use in `select` statements.
- Doesn't work in nested join.

> [Back to Query](#query-features-)