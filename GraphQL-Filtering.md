The implementation of a GraphQL Service requires a certain structure to follow for `Angular-Slickgrid` to work correctly (it will fail if your structure is any different than what is shown below).

### filterBy
The filtering uses `filterBy` with a structure which we think is flexible enough. The query will have a `filterBy` argument with an array of filter properties:
- `filterBy`: array of filter object(s) (see below)
  - `fieldName`: field name to filter
  - `fieldOperator`: a GraphQL enum (server side) that can have 1 of these choices
    - `<`, `>`, `>=`, `<`, `<=`, `<>`, `!=`, `=`, `==`, `*.`, `.*`, `IN`, `NIN`
      - `*.` is for string that startsWith
      - `.*` is for string that endsWith
      - `IN` and `NIN` (Not IN) are mainly used for multi-select filtering
  - `fieldValue`: field value

**Note:** the `filterBy` order is following the order of how the filter objects were entered in the array.
 
For example
```javascript
  users (first: 20, offset: 10, filterBy: [{fieldName: lastName, fieldOperator: '*', fieldValue: 'Jo'}]) {
    totalCount
    pageInfo {
      hasNextPage
    }
    nodes {
      name
      firstName
      lastName
      gender
    }
  }
```
