The pipes transform a route parameter (an `:id` of the url) to an `ObjectId`, or to the entity it references.

| Pipe                       | Gives                                                                        | When the id is malformed | When the entity does not exist |
| -------------------------- | ---------------------------------------------------------------------------- | ------------------------ | ------------------------------ |
| `ObjectIdPipe`             | an `ObjectId`                                                                | `400 Bad Request`        |                                |
| `RelationshipPipe`         | the entity whose model is the type of the parameter, or `undefined`          | `400 Bad Request`        | `undefined`                    |
| `RequiredRelationshipPipe` | the entity whose model is the type of the parameter                          | `400 Bad Request`        | `404 Not Found`                |

```ts
import { ObjectIdPipe, RequiredRelationshipPipe } from 'nestjs-mongo';

@Controller('products')
export class ProductController {
    constructor(private readonly productService: ProductService) {}

    @Get(':id')
    get(@Param('id', RequiredRelationshipPipe) product: Product) {
        return product.serialize(); // the Product of the id, loaded by the pipe
    }

    @Delete(':id')
    async remove(@Param('id', ObjectIdPipe) id: ObjectId) {
        await this.productService.delete(id);
    }
}
```

- The model is the TypeScript type of the parameter (`product: Product`): `emitDecoratorMetadata` must be enabled (it is in a NestJS project).
- The pipes query the connection of the model, and the soft deleted entities are not found.

Next: [Serialization](https://github.com/Pop-Code/nestjs-mongo/wiki/Serialization)
