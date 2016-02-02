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
 * map (hopefully)
* Do not plan to support:
 * tuples
 * records
 * class types
 * tokens (undecided)

The reason for not supporting tuples and records is that they have no direct equivalent in Java. In general, we think it is better to keep the relation between VDM variables and UI properties as clean as possible. We also feel that these types, while useful, are not essential for providing UI features. We are undecided on support for tokens. They map reasonably well to strings but there is a lot of annoying coding and decoding.

Classes are not supported because they would require the user to build the model class hierarchy on the UI side and that foils the goal of fast UI development. It also introduces a lot of headaches. 

In the future, support for tuples, records and tokens could be added as a small runtime library that provides Java versions of these constructs. As for classes, the code generator of Overture may be an interesting avenue to address them.

