I'm hoping the great and the good of the Speckleverse can help out my full brain :brain: and I am seeking any thoughts around the various options for the Objects.Navis object model. 

**Background**
All Navisworks models are an aggregation of n models which are represented as a hierarchical tree :deciduous_tree: `File > Level > Element > Component > Geometry` being the flattest, most basic example.

Each of these nodes is a List of that type. Different sources will populate the Model data attached to any of these nodes and it will vary by file type (e.g. Revit) and which node it applies it to. In order to aggregate many formats of the source models, the hierarchy will be different by type, reflecting how best to maintain informational and geometrical data completeness in a logical inheritance. If you imagine Type/Instance data being present on parents and children of a nested family, this may make sense to you. What may not is that depending on element type this may be arbitrarily applied at the Category, Type OR geometry level.

A closer look at a real-world example shows that the geometry of the model may be at inconsistent depths depending on the source. *the :ice_cube:s indicate a geometry node.*

![image](https://user-images.githubusercontent.com/760691/173408675-46f3eeb1-7cb1-4592-b48f-7ac327bf0cf9.png)

When the source is aggregated models from different authors, file sources and formats the resultant tree is, while logically consistent, difficult to manage as a data structure.

---

**Solutions**
I have sketched out 4 possible Speckle object structures to represent the information in a given selection of these model elements in a commit. Each has Pros and Cons which I'm still thinking about. The first is what the Rimshot App finished the hackathon with. Stream attached.

***The Tree-Object model*** *(as currently implemented)*

![tree-object-model|690x388, 75%](https://user-images.githubusercontent.com/760691/173408742-7ea6d427-5e58-41f2-92b5-9d2e200eeddb.png)

This is the implementation using Base objects of this nested tree. Each node is a Base object (Element) that in turn contains @Elements[] with each node being otherwise generically the same until the final 'leaf' node which is ALWAYS a geometry node.

https://latest.speckle.dev/streams/501258ee5f/commits/2d38ef519b

**Pros:**
* Maintains the parity with the source information
* No duplicate Elements
* Filtering by properties cascades to include/exclude descendant nodes

Cons:
* The nesting of Elements is unknowable and requires recursion
* The geometry nodes are potentially at many arbitrary depths (e.g. v. difficult to handle generically in grasshopper) 
![Canvas at 17;57;14](https://user-images.githubusercontent.com/760691/173408805-97093aa6-6139-4409-9ed9-02411716aa5f.png)

*attempting to map parent element property lists with child element geometry nodes from a quite simple demo file*

https://speckle.xyz/streams/b6a0f6c6de/commits/b4a71c385c?filter=%7B%22colorBy%22%3A%7B%22type%22%3A%22category%22,%22property%22%3A%22Properties.Element.Stanhope%20Asset%20Reference%22%7D%7D&c=%5B0.00327,0.03369,0.16274,-0.10182,-0.02169,0.00533,0,1%5D

* When it is deep nesting from IFC, say, it gets hairy.
<img width="283" alt="Screenshot 2022-06-13 at 17 58 34" src="https://user-images.githubusercontent.com/760691/173408874-b309701b-66c8-40ab-8e0a-b0ef16cbe578.png">

---
***The Reverse-Tree-Object model***
![reverse-tree-model|690x388, 75%](https://user-images.githubusercontent.com/760691/173408911-77e33d3b-5816-44ca-8e8c-3defed0d0486.png)

This starts with all Geometry nodes at the root and recursively records Ancestor nodes as a tree of *geometryless* Element objects

**Pros:**
* Position of geometry is consistent and knowable
* Ancestor data is retrievable is required

**Cons**
* Accessing ancestor data properties requires recursion
* Potential for duplicate Ancestors (obviated by detaching)
---
***Ancestry-Element-List model***

![ancestory-element-list-model|690x388, 75%](https://user-images.githubusercontent.com/760691/173408945-125d5cac-893b-4ca1-bc68-0f4a2cac3db3.png)

This replaces the object tree of ancestors with a List<Ancestors> ordered by the depth of the ancestor node in the tree.

**Pros:**
* Position of geometry is consistent and knowable
**Cons:**
* Potential for duplicate Ancestors elements (obviated by detaching)
* The parity of each ancestor list item and its source node will be lost as compared between geometry objects.
* Accessing ancestor data properties requires looping

---
***Ancestry-Property-List model***

![ancestory-property-list-model|690x388, 75%](https://user-images.githubusercontent.com/760691/173408982-5ae93c6b-aa05-45b7-9983-b791487ffd10.png)

Instead of ancestor nodes in a list, the properties of the geometry are populated as lists for each category:property_name ordered by the depth of the ancestor node in the tree

**Pros**
* All data preserved for a Geometry leaf node.
* Filtering by properties is straightforward (maybe not by the viewer)
* No duplicate objects (property values may be duplicated but I'm assuming detaching is unnecessary)

**Cons:**
* As ancestors may or may not have particular properties, the parity of each list item and its source node will be lost