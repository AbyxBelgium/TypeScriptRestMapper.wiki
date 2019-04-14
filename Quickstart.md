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
_HINT: Each of these classes can be very quickly generated using a good IDE, like IntelliJ._

**NOTE: this quickstart guide is still under construction. This will be finished as soon as possible.**