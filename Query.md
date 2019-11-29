Sorry, this documentation Wiki is still on progress. But actualy all features is has been tested in unit tests. You can learn it from there while waiting for this documentation to be done.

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
- [sort](#sort)
- [take](#take)
- [skip](#skip)
- [paginate](#paginate)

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
var q = [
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