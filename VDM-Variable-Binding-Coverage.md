This page lists the types of VDM variables that can be bound to the UI. Support for additional variables is added
in the `changedValue` method of the `UiBindListener`.

* Currently Supported:
 * int
 * real
 * bool
 * String (seq of char)
* Will Support:
 * sequence
 * set
* Do not plan to support:
 * map
 * tuples
 * records
 * class types
 * union types
 * tokens (undecided)

The reason for not supporting tuples and records is that they have no direct equivalent in Java. In general, we think it is better to keep the relation between VDM variables and UI properties as clean as possible. We also feel that these types, while useful, are not essential for providing UI features. We are undecided on support for tokens. They map reasonably well to strings but there is a lot of annoying coding and decoding.

Classes are not supported because they would require the user to build the model class hierarchy on the UI side and write significant code to convert between VDM Values and Java classes. This goes against the idea of fast UI development and also introduces several headaches.

Union types are not supported because they cannot be easily converted to and from Java. This lack of support extends to collections of heterogenous types.

In the future, support for tuples, records and tokens could be added as a small runtime library that provides Java versions of these constructs. As for classes, the code generator of Overture may be an interesting avenue to generate the hierarchy on the UI side. And a reflection-based library might be a way to avoid writing the conversion code.

