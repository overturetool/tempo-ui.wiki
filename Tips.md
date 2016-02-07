*Solutions to common stuff in TempoUI*

**TBD: expand and add snippets.**

Passing arguments to model functions
---
Use model properties to store parameters. Call function and pass arguments inside java

Triggering computed properties
---
Make computed property depend on update flag property. Switch flag on any operation that affects 
the computed property.

Working with tokens / quotes
----
Developing encode and decode functions. Always use token internals. For quotes, always use the `< >`wrappers.

Debugging the UI 
---
Launch the interpreter Overture project. Add jar as dependency. Add UI project as source.