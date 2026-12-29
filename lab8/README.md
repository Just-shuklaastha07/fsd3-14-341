# GraphQL

- a query language
- alternative of REST API


## Problem of REST API
- over fetching
- under fetching
- uses different endpoints APIs for different data

## GraphQL have three points
- query -> to read data
- mutation -> insert, update or delete
- subscription -> real time database updates (notification)

## Schema : structure of data (record)

it defines
```
type student {
    id: ID,
    name: String,
    email: String,
    rollNumber: String
}
```

## Types

Int, Float, String, Boolean, ID

## Resolvers

javascript functions responsible for providing the data requested by GraphQL.

```
const resolvers = {
    Query:{
        students: ()=>students,
    }
}
```
