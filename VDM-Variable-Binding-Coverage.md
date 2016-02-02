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

The reason for not supporting tuples and records is that they have no direct equivalent in Java. In general, we think it is better to keep the relation between VDM variables and UI properties as clean as possible. We also feel that these types, while useful, are not essential for providing UI features.

Classes are not supported because they would require the user to build the model class hierarchy on the UI side and that foils the goal of fast UI development. It also introduces a lot of headaches. Code generation of VDM classes may be an interesting avenue to address this.

