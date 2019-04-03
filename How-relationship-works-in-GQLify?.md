When we detect relationship in GQLify models, we turn relationships into `Hook`.

from: https://github.com/Canner/gqlify/blob/2bfb08cc1512075033f3aff81611ec8c12c0b541/packages/gqlify/src/gqlify.ts#L114-L115
```
const relations = createRelation(models);
const relationHooks = createRelationHooks(relations);
```

### Relationship overview
https://www.gqlify.com/docs/relationship-overview

### How is relationship detected?
For example:
```graphql
type User @GQLifyModel(dataSource: "memory", key: "users") {
  id: ID! @unique @autoGen # auto generate unique id
  username: String!
  email: String
  books: [Book!]!
}

type Book @GQLifyModel(dataSource: "memory", key: "books") {
  id: ID! @unique @autoGen # auto generate unique id
  name: String!
  author: User!
}
```

GQLify will iterate all fields and find if there are relation field pointing to other models. If the models point to each other, it's a `bi-directional` relationship. For the example schema, `User` and `Book` will have a `bi-directional one-to-many` relationship.

In the next step, we'll turn this relationship into a hook, which is responsible for create/update/delete/query the data in graphql.

### What is Hook?
From: https://github.com/Canner/gqlify/blob/2bfb08cc1512075033f3aff81611ec8c12c0b541/packages/gqlify/src/hooks/interface.ts
```ts
export interface Hook {
  // create
  wrapCreate?: (context: CreateContext, createOperation: () => Promise<any>) => Promise<any>;

  // update
  wrapUpdate?: (context: UpdateContext, updateOperation: () => Promise<any>) => Promise<any>;

  // delete
  wrapDelete?: (context: DeleteContext, destroyOperation: () => Promise<any>) => Promise<any>;

  // query
  resolveFields?: IResolverObject;
}
```

`Hook` works like a koa middleware, we'll call them before we call `create/update/delete` operation of dataSource.

As For query, we use `resolveFields` method to join data.

For example in our user-book example

https://github.com/Canner/gqlify/blob/2bfb08cc1512075033f3aff81611ec8c12c0b541/packages/gqlify/src/hooks/relationHook.ts#L25-L26

We'll create a `biOneToMany` relation hook.

In this hook, for `User` (one-side of the one-to-many relationship), we implement `wrapCreate`, `wrapUpdate` to deal with the relationship during create/update.
https://github.com/Canner/gqlify/blob/2bfb08cc1512075033f3aff81611ec8c12c0b541/packages/gqlify/src/hooks/biOneToMany.ts#L56-L132

When we query `books` in graphql query,
```graphql
users { id books {id}}
```
We call the corresponding field (`books`) in `resolveFields` method:
https://github.com/Canner/gqlify/blob/2bfb08cc1512075033f3aff81611ec8c12c0b541/packages/gqlify/src/hooks/biOneToMany.ts#L130

It will join the books data using user data we fetched from dataSource.

### How does relation hook call `DataSource` methods?
For our user-books example, we have a `bi one-to-many` relationship, so we use `OneToMany` implementation.

For example, to join the `to-many` data from `one-side`, we call `findManyFromOneRelation` method
https://github.com/Canner/gqlify/blob/2bfb08cc1512075033f3aff81611ec8c12c0b541/packages/gqlify/src/relation/oneToMany.ts#L107-L110


