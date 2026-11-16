`save()` writes a whole entity, `patch()` changes some properties. Both validate the entity and run the [lifecycle hooks](https://github.com/Pop-Code/nestjs-mongo/wiki/Lifecycle-hooks).

## Insert

An entity without `_id` is inserted:

```ts
const product = Object.assign(new Product(), { name: 'T-shirt', price: 15, tags: ['summer'] });
await this.products.save(product);
product._id; // set by the insert
```

An entity with an `_id` set by your code is inserted too, when no document has this `_id`.

## Update the whole entity

An entity with an `_id` is updated: every property is written with `$set`, the properties set to `undefined` are removed with `$unset`, and `updatedAt` is set:

```ts
const product = await this.products.findOneOrFail({ _id: id });
product.price = 12;
product.barcode = undefined; // removed from the document
await this.products.save(product);
```

`save()` writes what the entity holds: when two requests load the same document and save it, the last one overwrites the changes of the first.
To prevent it, change only some properties with `patch()`, or add a [`@Version()`](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) property.

## Change some properties

`patch()` applies the changes to the entity, validates the whole entity, and writes only the changed properties:

```ts
const product = await this.products.findOneOrFail({ _id: id });
await this.products.patch(product, { price: 12, barcode: undefined }); // $set price, $unset barcode
product.price; // 12
```

It throws an `EntityNotFoundException` (`404`) when the document does not exist anymore.

## Many entities

```ts
await this.products.insertMany([tshirt, cap]); // new entities of one model, with one insertMany
await this.products.saveMany([tshirt, cap]); // save() for each entity, one after the other
```

## Options

| Option             | Does                                                                                     |
| ------------------ | ---------------------------------------------------------------------------------------- |
| `skipValidation`   | writes without validation                                                                |
| `validatorOptions` | the class-validator options, for example `{ groups: ['admin'] }`                         |
| `skipHooks`        | does not run the lifecycle hooks                                                         |
| driver options     | every `InsertOneOptions` / `UpdateOptions` of the driver (`writeConcern`...)             |

```ts
await this.products.save(product, { skipHooks: true, writeConcern: { w: 'majority' } });
```

## Errors

| Error                       | When                                                                                     |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| `EntityValidationException` | the entity is not valid, see [Validation](https://github.com/Pop-Code/nestjs-mongo/wiki/Validation) |
| `DuplicateKeyException`     | a value is already used in a unique index                                                |
| `OptimisticLockException`   | the document changed since it was loaded, see [Optimistic locking](https://github.com/Pop-Code/nestjs-mongo/wiki/Optimistic-locking) |
| `EntityNotFoundException`   | `patch()` of a document that does not exist                                              |

Next: [Atomic updates](https://github.com/Pop-Code/nestjs-mongo/wiki/Atomic-updates)
