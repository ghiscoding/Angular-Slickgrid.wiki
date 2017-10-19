The implementation of a GraphQL Service requires a certain structure to follow for `Angular-Slickgrid` to work correctly (it will fail if your structure is any different than what is shown below).

### orderBy
The sorting uses `orderBy` as per this [GitGub Suggestion](https://github.com/graphql/graphql-relay-js/issues/20#issuecomment-220494222) of a Facebook employee. The query will have this argument:
- `orderBy`: array of sorting object (see below)
  - `sort`: field name to sort
  - `direction`: `ASC` or `DESC` (must be an `enum` type on server side with those 2 values)

**Note:** the sort is following the order of how the sort object are entered in the array.
 
For example
```javascript
  users (first:20, offset: 10, orderBy:[{sort: emailAddress, direction: ASC}, {sort: accountNumber, direction: DESC}]) {
    totalCount
    pageInfo {
      hasNextPage
    }
    nodes {
      name
      emailAddress
      accountNumber
      gender
    }
  }
```
