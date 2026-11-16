Two ways to page a list: by position (`skip` / `limit`), or after the last item of the previous page (a cursor).

## By position

`paginate()` returns a page and the count of all the documents that match the filter:

```ts
const page = await this.products.paginate({ tags: 'summer' }, { skip: 20, limit: 10, sort: { price: 1 } });
page.count; // 134: all the summer products
page.data; // Product[]: the products 21 to 30
```

| Option  | Default |
| ------- | ------- |
| `skip`  | `0`     |
| `limit` | `50`    |
| `sort`  | not set |

Simple, and it gives the total for a page navigation. On large collections, a big `skip` is slow: MongoDB still reads the skipped documents.

## By cursor

`paginateByCursor()` sorts by `_id` and returns the items after the `_id` of the last item of the previous page:

```ts
const first = await this.products.paginateByCursor({ tags: 'summer' }, { limit: 10 });
first.data; // Product[]
first.next; // the ObjectId to pass as `after`, undefined on the last page

const second = await this.products.paginateByCursor({ tags: 'summer' }, { limit: 10, after: first.next });
```

| Option      | Default | Does                                             |
| ----------- | ------- | ------------------------------------------------ |
| `limit`     | `50`    | the size of a page                               |
| `after`     | not set | the `next` value of the previous page            |
| `direction` | `1`     | `1` sorts by `_id` ascending (oldest first), `-1` descending (newest first) |

Fast on any size of collection, for an "infinite scroll" or an export. It does not give the total count.

## From a query string

`Filter` is a class for the pagination parameters of a request (`?skip=0&limit=10&orderBy=price:asc,name:desc`).
Extend it to add your criteria, and use it with an [`EntityService`](https://github.com/Pop-Code/nestjs-mongo/wiki/Repositories-and-services):

```ts
import { Type } from 'class-transformer';
import { IsNumber, IsOptional } from 'class-validator';
import { Filter, PaginatedData } from 'nestjs-mongo';

export class ProductFilter extends Filter {
    @IsNumber()
    @IsOptional()
    @Type(() => Number)
    maxPrice?: number;

    toQuery() {
        return this.maxPrice !== undefined ? { price: { $lte: this.maxPrice } } : {};
    }
}

export class ProductPage extends PaginatedData<Product> {}

@Controller('products')
export class ProductController {
    constructor(private readonly productService: ProductService) {}

    @Get()
    async list(@Query(new ValidationPipe({ transform: true })) filter: ProductFilter) {
        return await this.productService.list(filter, ProductPage); // { count, data }
    }
}
```

| `Filter` property | Default       | Rules                                         |
| ----------------- | ------------- | --------------------------------------------- |
| `skip`            | `0`           | an integer                                    |
| `limit`           | `50`          | a positive integer, 500 at most               |
| `orderBy`         | `['_id:asc']` | `property:asc` or `property:desc`, comma separated |

Next: [Aggregations](https://github.com/Pop-Code/nestjs-mongo/wiki/Aggregations)
