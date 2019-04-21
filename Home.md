The TypeScriptRestMapper package provides an easy-to-use and efficient way to automatically construct a service, which is capabel of performing REST CRUD-operations. No need to manually perform HTTP-requests, receive results, perform error handling and parse JSON into true TypeScript-objects. You only need to instanciate a new Service, with the correct type of object and you can start consuming REST API's immediatly.

This is the main wiki-page for this project. If you want to start quickly and see some real-life examples, you can follow our [Quickstart](quickstart) guide. If you want a more in-depth and thorough explanation of the different concepts present in this package, you can read following pages in the order given here:

1. [Entity](Entity)
2. [Service](Service)

## FAQ:
**Q:** I'm getting a console warning telling me that some property was not found on the results. What does this mean?
**A:** This warning is automatically generated when you've annotated a field with a `Read()` decorator, that's not found in the REST response. The warning can help you track down bugs.