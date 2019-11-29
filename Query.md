Sorry, this documentation Wiki is still on progress. But actualy all features is has been tested in unit tests. You can learn it from there while waiting for this documentation to be done.

> [Back to Home](https://github.com/aalfiann/fly-json-ql/wiki/Home)

---

### CRUD function :
- [select](#select)
- [insert](#insert)
- [update](#update)
- [modify](#modify)
- [delete](#delete)

---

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
      into:'data_user',
      values:[
        // add new data here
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

Example:
```javascript
var query = [
  {
    update: {
      from:'data_user',
      where:[
        ['name','==','aziz']
      ],
      set:{
        id:'1',
        name:'aziz alfian'
      }
    }
  }
];
```
> [Back to CRUD](#crud-function-)

### modify
Modify is similar with update but the difference is, this will replace old object with the new object only.

Required property for `update` :
- **from** {string} : name of data table.
- **where** {array} : where clause for update.
- **set** {object} : new object for update.

Example:
```javascript
var query = [
  {
    modify: {
      from:'data_user',
      where:[
        ['name','==','aziz']
      ],
      set:{
        name:'aziz alfian'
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

Example:
```javascript
var query = [
  {
    delete: {
      from:'data_user',
      where:[
        ['id','==','1']
      ]
    }
  }
];
```
> [Back to CRUD](#crud-function-)

---