This guide quickly explains the concepts required to get started with this package and automatically consume API's. If you want a more thorough, in-depth explanation, follow [Home](this).

## Example API
We will be querying an example API that returns blog posts, categories and users. Each of these items constitute a new [Entity](`Entity`). The JSON-format returned for each of these entities, is shown below:

**Post**
```json
{
  "id": 1,
  "title": "Example post",
  "body": "Lorem ipsum dolor sit amet.",
  "categories": [
    {
      "id": 1,
      "name": "News"
    },
    {
      "id": 2,
      "name": "General"
    }]
}
```

**Category**
```json
{
  "id": 3,
  "name": "Example"
}
```

**User**
```json
{
  "id": 1,
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@example.com"
}
```

## Entities
We will be creating a new class for each of these items. Every class needs to inherit from `Entity`, as these items form information that we will be retrieving from our API later on.

**Post**
```typescript
import {Entity} from "typescript-rest-mapper";

export default class Post extends Entity {
  private _title: string;
  private _body: string;
  private _categories: Category[];
  
  public get title(): string {
    return this._title;
  }

  public set title(title: string) {
    this._title = title;
  }

  public get body(): string {
    return this._body;
  }

  public set body(body: string) {
    this._body = body;
  }

  public get categories(): Category[] {
    return this._categories;
  }

  public set categories(categories: Category[]) {
    this._categories = categories;
  }
}
```

**Category**
```typescript
export default class Category {
  private _name: string;

  public get name(): string {
    return this._name;
  }

  public set name(name: string) {
    this._name = name;
  }
}
```

**User**
```typescript
export default class User {
  private _firstName: string;
  private _lastName: string;
  private _email: string;

  public get firstName(): string {
    return this._firstName;
  }

  public set firstName(firstName: string) {
    this._firstName = firstName;
  }

  public get lastName(): string {
    return this._lastName;
  }

  public set lastName(lastName: string) {
    this._lastName = lastName;
  }

  public get email(): string {
    return this._email;
  }

  public set email(email: string) {
    this._email = email;
  }
}
```
_HINT: Each of these classes can be very quickly generated using a good IDE, like IntelliJ._

TypeScript Rest Mapper requires you to follow some conventions in declaring the properties of an `Entity`. The field should be named the same as in the REST API, but with an underscore at the front. A `set()` and `get()` method should be provided for every field, but without the underscore.

## Decorators
Now, at this point we know what values the API returns and we can start annotating the fields of our entities with the correct decorators. There are 3 important decorators available:

* `Read()`: This decorator is used to annotate a field that must be read from your REST API responses. Every field of an `Entity` annotated with `Read()` will automatically be filled in when calling `retrieve()` or `list()` on an associated `Service`.
* `Store()`: This decorator indicates that the associated field is used to store an entity through the REST API. It will be used when calling `store()` on an associated `Service`.
* `Update()`: This decorator indicates that the associated field is used to update an entity through the REST API. It will be used when calling `update()` on an associated `Service`.

For each of these decorators, there is an array counterpart that should be used when the annotated field contains an array. A [limitation currently posed](https://github.com/AbyxBelgium/TypeScriptRestMapper/issues/1) by TypeScript, requires you to explicitly specify the type of objects stored in the array. The following three decorators should be used when working with arrays:

* `ReadArray(type)`: Treats the associated field of the received response from the API as an array and fill it in completely. Example: `ReadArray(Post)` when annotating a field `_posts: Post[]`.
* `StoreArray(type)`: Array analogue of the `Store()` decorator.
* `UpdateArray(type)`: Array analogue of the `Update()` decorator.

**NOTE: this quickstart guide is still under construction. This will be finished as soon as possible.**