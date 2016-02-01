These steps require a model that respects the [[ Tempo Modelling Restrictions]].

Step 1: Building the Model API
---

The `ModelAPI` is a Java class that exposes operations of the VDM model to the UI. These exposed operations
can then be bound to UI events so that they are triggered when the event occurs. 

This class must be handwritten since we do not want all operations to be visible to the UI. In addition, we may want to perform some manual encoding of data (for example, to build VDM records).

Step 2: Building the DataModel
---

Step 3: Putting it all together
---