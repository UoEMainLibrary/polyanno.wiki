---


![University of Edinburgh Polyanno](https://github.com/UoEMainLibrary/polyanno/wiki/images/polyannoFullLogoLowRes.png)


# UI Objects


---


## Contents


* ### [Introduction](#Introduction)

* ### [UI Objects](#UI-Objects)

*  [Editors](#Editors)
*  [Selected](#Selected)
*  [Leaflet](#Polyanno.L)


---


# Introduction


These are the objects that are used to handle the processes within the UI to allow verification processes before committing the changes to the annotation model objects themselves.



---
## Polyanno.selected


This is used to temporarily gather the different "equivalent" objects (that share a common annotation relationship e.g. are all bodies of one) that are being handled simultaneously to prevent unecessary repeated lookups through the annotation models properties.




### Usage Example

```js

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
vectors | `Polyanno.collections Object` | | Polyanno collection of Polyanno.vector objects that are currently being handled
transcriptions | `Polyanno.collections Object` | | Polyanno collection of Polyanno.transcription objects that are currently being handled
translations | `Polyanno.collections Object` | | Polyanno collection of Polyanno.translation objects that are currently being handled
targets | `Polyanno.collections Object` | | Polyanno collection of any valid JavaScript objects that are currently being handled
currentlyEditing | `Boolean` | false | If true then 
currentlyDeleting | `Boolean` | false | If true then 







### Methods (Singular)

Method | Returns | Description
--- | --- | --- 
**getAll()** | `Object` | Returns all the arrays of the currently handled objects in a dictionary object structure.
**reset()** | `this` | Empties all the arrays of the selected object.
**setSelected(** docs **)** | `this` | Accepts an object with the same properties as Polyanno.selected to update their values.
**setVector(** vector **)** | `this` | Converts the chosen Leaflet vector object into a Polyanno.vector object and stores it in the Polyanno.selected properties.



---

# Editors


The editors are the boxes within the UI that the user can interact with and all the supporting information (the objects not directly seen but linked via the annotation models handled) for them.


---
## Polyanno.editor




### Usage Example

```js

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
DOM | `DOM` | undefined | The HTML object of the editor within the UI.
id | `String` | Random | The HTML id assigned ot the editor DOM object.
docs.vectors | `Array` | Polyanno.selected.vectors.array | The vectors handled within this editor.
docs.transcriptions | `Array` | Polyanno.selected.transcriptions.array | The transcriptions handled within this editor.
docs.translations | `Array` | Polyanno.selected.translations.array | The translations handled within this editor.
targets | `Array` | Polyanno.selected.targets | The other objects handled within this editor not defined by Polyanno object type.
type | `String` | undefined | The type of Polyanno object that this editor allows the user to directly interact with e.g. transcription.



### Methods (Singular)

Method | Returns | Description
--- | --- | --- 
**update(** options **)** | `this` | Updates the properties of this editor to the include the options.
**closeEditor()** | `this` | Closes this editor and updates the relevant variables in the process.
**setSelected()** | `this` | Resets the Polyanno.selected property values to those of the Polyanno.editor.docs.
**checkDocs(** document_id, type **)** | `Boolean` | Returns true if the docs are included in those of this editor.



### Events (Singular)

None.


---
## Polyanno.editors


The collection containing all the Polyanno.editor objects being handled by the page.





### Usage Example

```js

```



### Methods (Plural)

* Methods inherited from Polyanno.collections

Method | Returns | Description
--- | --- | --- 
**removeEditor(** id **)** | `this` | Removes this editor from the collection.
**closeAll()** | `this` | Closes all the editors currently open in the page.
**openEditor(** textType **)** | `this` | Creates a new Polyanno.editor object and adds it to the collection.
**ifOpen(** fromType **)** | `Object` | If this editor is currently open in the page then it shakes it to get the users attention, else it opens it up in the page.
**findAllByDoc(** docId, type **)** | `Array` | Returns array of Polyanno.editor objects that are handling that object in their docs property.
**findOneByDoc(** docId, type **)** | `Polyanno.editor Object` | Returns first Polyanno.editor that is handling that object in its docs property.



### Events (Plural)

* Methods inherited from Polyanno.collections




---

# Leaflet


This is used for the interactions with the LeafletJS package and the associated plugins underneath Polyanno.


---
## Polyanno.L




### Usage Example

```js

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
DOM | `DOM` | undefined | The HTML object of the editor within the UI.
id | `String` | Random | The HTML id assigned ot the editor DOM object.




### Methods (Singular)

Method | Returns | Description
--- | --- | --- 
**update(** options **)** | `this` | Updates the properties of this editor to the include the options.






---- 



