OData Backend Service to get data from a backend server with OData.

This service is in the work... it's coming, stay tuned... 

The service supports with/without cursor, the GraphQL query output will be different depending on what the flag is set to.

#### With cursor
With cursor, the query can have 4 arguments (`first`, `after`, `last`, `before`), for example:
```javascript
  users (first:20, after:"YXJyYXljb25uZWN0aW9uOjM=") {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      node {
        name
        gender
      }
    }
  }
```

#### Without cursor
Without cursor, the query can have 3 arguments (`first`, `last`, `offset`), for example:
```javascript
  users (first:20, offset: 10) {
    totalCount
    pageInfo {
      hasNextPage
    }
    nodes {
      name
      gender
    }
  }
```