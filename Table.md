Use the `Table` component to quickly display information about an array of objects into a table (such as the ones returned by the query functions). You can also configure it to support the sorting of the rows.

## Simple table

On its simplest form, `Table` only requires a `data` prop containing an array of objects as well as a `columns` prop, an array of objects specifying the columns to be used and how to render the cells in that column.

An item in `columns` may have the following keys:
* `key` (required): a unique `key` among the columns.
* `header` (required): something to display on the first row of the table.
* `render`: when rendering the cell located in the i<sup>th</sup> row and the current column, `render` is passed the i<sup>th</sup> item in `data`. If `render` is not specified, `data[i][key]` will be used to render instead.
* `sorting`: a `Sorting` parameter. See the next section.
* `onChangeSorting`: a callback when the sorting changes. See the next section.
* `headerClassName`: given to the `th` element.
* `cellClassName`: given to every `td` element.

Suppose we have a `User` interface:
```typescript
interface User {
  name: string;
  age: number;
}
```

The following creates a two-column table where the first column displays the name of the person and the second column displays “Minor” or “Adult” depending on their age:
```typescript
// Get it somehow.
users: User[] = ...

columns = [
  {
    key: "name",
    header: "Name"
  },
  {
    key: "type",
    header: "Type",
    render: (user) => user.age < 18 ? "Minor" : "Adult"
  }
];

return <Table data={users} columns={columns}/>;
```

## Sorting

Django REST Framework supports the ordering of the results (see [`OrderingFilter`](https://www.django-rest-framework.org/api-guide/filtering/#orderingfilter)).

Each column in a `Table` may be in three states: unsorted, in ascending order or in descending order. These three states are represented by the `Sorting` enum (respectively `Unsorted`, `Ascending` and `Descending`.

As stated before, the `columns` items accept a `sorting` key which is `undefined` by default. Giving it a state holding a `Sorting` value will cause an arrow to appear on the right of the header, indicating the sorting, like in the example:

