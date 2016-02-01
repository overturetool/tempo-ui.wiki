This guide provides step-by-step instructions for building a new Tempo UI. Refer to the
`example` folder in the main repo to follow along. 

Step 0: Bootstrap
---
A TempoUI is essentially a [DukeScript](https://dukescript.com/) project with some additional code to extend the bindings towards VDM. Speaking of which, the DukeScript documentation is a valuable resource for TempoUIs.

To create an initial UI project, we use Maven archetypes (see https://github.com/dukescript/maven-archetypes):
```
mvn archetype:generate 
    -DarchetypeGroupId=com.dukescript.archetype
    -DarchetypeArtifactId=knockout4j-archetype 
    -DarchetypeVersion=0.9
```

This will create a root folder for your project with 2 modules: `client` and `js`. We ignore `js`. You can rename the modules however but we will leave them as is. The `client` model will some demo code from the DukeScript archetype. You can either use it as a starting point or delete it.

Now, add TempoUI as a dependency to the `client/pom.xml`:

```
<dependency>
  <groupId>org.overturetool</groupId>
  <artifactId>tempoui</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency> 
```

At this point, you should be able to `mvn compile`.



Step 1: Building the Model API
---
The first step of actual UI development is building an API for the UI to interact with the model. The `ModelAPI` (or whatever else you want to call it) is a handwritten Java class that exposes the VDM model operations that we want to trigger from the UI. This class is handwritten for two reasons:
* we only want to expose a subset of operation
* we may need to do encoding values from the UI into VDM values

In the future, we would like to generate this class from a configuration and automate the encoding. But for now, it's manual. To expose a given VDM operation, use something like:
```

```

The `ModelAPI` is a Java class that exposes operations of the VDM model to the UI. These exposed operations
can then be bound to UI events so that they are triggered when the event occurs. 

This class must be handwritten since we do not want all operations to be visible to the UI. In addition, we may want to perform some manual encoding of data (for example, to build VDM records).

Step 2: Building the DataModel
---

Step 3: Putting it all together
---