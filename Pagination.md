A list page shows a few items at a time. This page shows the two ways to load a page of entities, and how to read the page parameters of a request.

The examples are methods of the `ProductService` of [Finding entities](https://github.com/Pop-Code/nestjs-mongo/wiki/Finding-entities):
`this.products` is the repository of the `Product` model.

## By position: `paginate()`

Page 3 of a list of 10 items per page skips the first 20 products and loads the next 10. `paginate()` also counts all the products that match
the filter, to show "134 products" and the number of pages:

```ts
async listSummer(page: number): Promise<{ count: number; data: Product[] }> {
    return await this.products.paginate(
        { tags: 'summer' }, // the filter
        { skip: (page - 1) * 10, limit: 10, sort: { price: 1 } } // the page
    );
}
```

`listSummer(3)` returns `{ count: 134, data }`: `count` is the count of all the summer products, `data` the products 21 to 30, by price.

| Option  | Default | Does                                  |
| ------- | ------- | ------------------------------------- |
| `skip`  | `0`     | the count of products to skip         |
| `limit` | `50`    | the count of products of the page     |
| `sort`  | not set | the order of the products             |

Use it for a list with page numbers. On a very large collection a big `skip` is slow, because MongoDB still reads the skipped documents.

## After the last item: `paginateByCursor()`

For an "infinite scroll" or an export, load the products after the last product of the previous page. `paginateByCursor()` sorts by `_id`,
and gives the value to pass to get the next page:

```ts
async scroll(after?: ObjectId): Promise<{ data: Product[]; next?: ObjectId }> {
    return await this.products.paginateByCursor({ tags: 'summer' }, { limit: 10, after });
}
```

`scroll()` returns the first 10 products and a `next` value. The client sends it back to get the next page: `scroll(next)` returns the 10 next products,
and so on. On the last page, `next` is `undefined`.

| Option      | Default | Does                                                                          |
| ----------- | ------- | ----------------------------------------------------------------------------- |
| `limit`     | `50`    | the count of products of the page                                             |
| `after`     | not set | the `next` value of the previous page                                         |
| `direction` | `1`     | `1`: oldest first (ascending `_id`), `-1`: newest first                        |

It is fast on any size of collection, but it does not count the products, and you can not jump to a page number.

## Read the page from a request

A list endpoint receives the page in the query string: `GET /products?skip=20&limit=10&orderBy=price:asc`. The `Filter` class holds these
parameters and validates them. Extend it to add your own criteria, and turn them into a mongodb filter in `toQuery()`:

```ts
// product.filter.ts
import { Type } from 'class-transformer';
import { IsNumber, IsOptional } from 'class-validator';
import { Filter, PaginatedData } from 'nestjs-mongo';

export class ProductFilter extends Filter {
    @IsNumber()
    @IsOptional()
    @Type(() => Number) // the query string values are strings
    maxPrice?: number; // ?maxPrice=20

    toQuery() {
        return this.maxPrice !== undefined ? { price: { $lte: this.maxPrice } } : {};
    }
}

// the response: { count, data }
export class ProductPage extends PaginatedData<Product> {}
```

| `Filter` property | Default       | Accepts                                                         |
| ----------------- | ------------- | --------------------------------------------------------------- |
| `skip`            | `0`           | an integer                                                      |
| `limit`           | `50`          | a positive integer, 500 at most                                 |
| `orderBy`         | `['_id:asc']` | `property:asc` or `property:desc`, several separated by commas |

The `list()` method of an [`EntityService`](https://github.com/Pop-Code/nestjs-mongo/wiki/Repositories-and-services#entityservice) runs the query of a filter.
With a `ProductService` that extends `EntityService<Product>`, the controller is:

```ts
// product.controller.ts
@Controller('products')
export class ProductController {
    constructor(private readonly productService: ProductService) {}

    @Get()
    async list(@Query(new ValidationPipe({ transform: true })) filter: ProductFilter): Promise<ProductPage> {
        // GET /products?maxPrice=20&limit=10&orderBy=price:asc
        return await this.productService.list(filter, ProductPage);
    }
}
```

The `ValidationPipe` creates the `ProductFilter` from the query string and validates it: `?limit=1000` is rejected with a `400 Bad Request`.

Next: [Aggregations](https://github.com/Pop-Code/nestjs-mongo/wiki/Aggregations)
