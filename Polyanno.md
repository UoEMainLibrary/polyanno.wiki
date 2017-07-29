---


![University of Edinburgh Polyanno](https://github.com/UoEMainLibrary/polyanno/wiki/images/polyannoFullLogoLowRes.png)

# Polyanno API Objects


---


## Contents


* ### [Introduction](#Introduction)

* ### [Generic Polyanno Objects](#Generic-Polyanno-Objects)

*  [URLs](#Polyanno.urls)
*  [Colours](#Polyanno.colours)
*  [HTML](#Polyanno.HTML)
*  [Image](#Polyanno.image)
*  [Effects](#Polyanno.intEffects)

* ### [Annotation Model Objects](#Annotation-Model-Objects)

*  [Collections](#Polyanno.collections)
*  [Annotations](#Annotations)
*  [BaseAnnotationObject](#Polyanno.baseAnnotationObject)
*  [BaseTextObject](#Polyanno.baseTextObject)
*  [Transcriptions](#Transcriptions)
*  [Translations](#Translations)
*  [Vectors](#Vectors)

* ### [UI Objects](#UI-Objects)

*  [Editors](#Editors)
*  [Selected](#Selected)
*  [Leaflet](#Polyanno.L)

* ### [Processes](#Processes)

*  [textBox](#textBox)
*  [textHighlighting](#textHighlighting)
*  [linkingEquals](#linkingEquals)
*  [buildingParents](#buildingParents)


---


# Introduction


This documentation covers the objects, their properties, methods, and events that are used within the Polyanno package. 

The package was originally only being designed specifically for use by the University of Edinburgh's website before the decision was made to share it as an API, so there are still general global variables listed within the package leftover from the development process. Things are slowly being restructured to be exposed and formatted for ease of use by other developers but this documentation will only provide information about the variables that have been moved under the Polyanno object (so used through use of Polyanno.variable_name format). Please be patient during this process!


---


# Generic Polyanno Objects


These are objects that are unlikely to be used directly when working with the original intended use cases of Polyanno, however they may be used by those wishing to adapt the package for more experimental applications. They define the shared features of the other Polyanno objects that inherit from them.





### Usage Example

```js

```



---
## Polyanno.urls


These are the important urls used if using any of the in-built AJAX REST API support to connect a Polyanno application to a REST back end, with defaults defined to support basic default usage of the Polyanno Storage Node package. These are used to define the URIs needed for the id properties of the annotation model components.



### Usage Example

```js
// Changing the value of the URL used for generating Polyanno.vector ids:

Polyanno.urls.vector = "https://myexample.com/vectors";


// So now if a new vector is created the id will use the new url:

var defaultVec = new Polyanno.vector(opts);

//// -->  defaultVec.id = "https://myexample.com/vectors/23984729562893659"

```




### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
**vector** | `String` | window.location.host + "/api/vectors/" | 
**transcription** | `String` | window.location.host + "/api/transcriptions/" | 
**translation** | `String` | window.location.host + "/api/translations/" | 
**annotation** | `String` | window.location.host + "/api/annotations/" | 



### Methods

None.


### Events

None.


---
## Polyanno.colours


Because there are various situations where the colours change throughout use of the package, rather than leaving users to manually override the defaults in each situation, the colours used are defined in one object, Polyanno.colours, which can be redefined for more effective adaption.




### Usage Example

```js
// Changing the colour of the vectors during the highlighting process:

Polyanno.colours.highlight.vector = "white";


```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
**highlight** | `Object` | NA | 
**default** | `Object` | NA | 
**processing** | `Object` | NA | 



**Polyanno.colours.highlight Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**editor** | `String` | `"#EC0028"` | HTML colour
**vector** | `String` | `"#EC0028"` | HTML colour
**span** | `String` | `"#EC0028"` | HTML colour



**Polyanno.colours.default Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**editor** | `String` | `"buttonface"` | HTML colour
**vector** | `String` | `"#03f"` | HTML colour
**span** | `String` | `"transparent"` | HTML colour



**Polyanno.colours.processing Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**editor** | `String` | `"yellow"` | HTML colour
**vector** | `String` | `"yellow"` | HTML colour
**span** | `String` | `"yellow"` | HTML colour



### Methods

Method | Returns | Description
--- | --- | --- 
**connectColours(** object, type, action **)** | `this` | For a given object of type vector, editor, or span, the "equivalent" objects of the other types (those sharing a common annotation model feature) are all highlighted to their Polyanno.colours.process colours.
**highlightThis.vector(** chosenVector, colourChange **)** | `this` | Changes the chosen vector to the chosen HTML colour.
**highlightThis.editor(** chosenEditor, colourChange **)** | `this` | Changes the chosen editor to the chosen HTML colour.
**highlightThis.span(** chosenSpan, colourChange **)** | `this` | Changes the chosen span highlight to the chosen HTML colour.



### Events

None.


---
## Polyanno.HTML


These are the objects containing the variables that contain the HTML (as strings) used to dynamically generate the DOM.




### Usage Example

```js
// Changing the symbol for the transcriptions:



```




### Properties

![Menu Showing Symbols](https://github.com/UoEMainLibrary/polyanno/wiki/images/NewVectorMenuOpen.png)
*The symbol used on the add new transcription button is defined in the Polyanno.HTML.symbols.transcription property*

**Polyanno.HTML.symbols Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**transcription** | `String` |  | HTML stored as String
**translation** | `String` |  | HTML stored as String
**discussion** | `String` |  | HTML stored as String
**newAnnotation** | `String` |  | HTML stored as String
**textHighlightingCut** | `String` |  | HTML stored as String
**textHighlightingOthers** | `String` |  | HTML stored as String
**textHighlighting.transcription** | `String` |  | HTML stored as String
**textHighlighting.translation** | `String` |  | HTML stored as String
**buildingParents** | `String` |  | HTML stored as String
**buildingParent.transcription** | `String` |  | HTML stored as String
**buildingParent.translation** | `String` |  | HTML stored as String
**connectingEquals.transcription** | `String` |  | HTML stored as String
**connectingEquals.translation** | `String` |  | HTML stored as String
**showAlternatives** | `String` |  | HTML stored as String



**Polyanno.HTML.popups Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**connectingEquals** | `String` | "" | HTML stored as String
**textHighlighting** | `String` | "" | HTML stored as String
**children** | `String` | "" | HTML stored as String



**Polyanno.HTML.buildingParents Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**Transcriptions** | `String` | "" | HTML stored as String
**Translations** | `String` | "" | HTML stored as String



### Methods

None.


### Events

None.



---
## Polyanno.image


This is the information relating to the handling of the image itself.



### Usage Example

```js


```




### Methods

Method | Returns | Description
--- | --- | --- 
**generateRegionURL(** coordinates **)** | `String` | Generates the URL parameters for the region of the image given the coordinates.
**outerRectangle(** coordinates **)** | `String` | Generates the coordinates of the outer rectangle containing the region - simplified.
**getIIIFURL(** imageJSON, coordinates, format **)** | `String` | Generates the IIIF API URL for the given image and parameters.
**findTitle(** metadata **)** | `String` | Identifies the document title from the given metadata.
**findDescription(** metadata **)** | `String` | Identifies the document description from the given metadata.


### Events

None.




---
## Polyanno.intEffects


The properties of this object are used to define the JS and CSS effect functions used to animate the DOM during default Polyanno behaviour.


![Menu Showing Symbols](https://github.com/UoEMainLibrary/polyanno/wiki/images/buildingParents2.png)
*The spans of the transcriptions being added (in the editor on the right) during the buildingParents process are animated using the callbacks defined in the Polyanno.intEffects.buildingParents.transcription property*

### Usage Example


```js

// 



```





### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
**editor** | `Function` | `null` | Animation callback for the editor UI whilst the buildingParents process is live.
**buildingParents** | `Object` | | See the BuildingParents Effects Object below for more information.



**intEffects.buildingParents Object Properties**

Not to be confused the Polyanno.buildingParents object (sorry for this)!

Property | Type | Default | Description
--- | --- | --- | --- 
**transcription** | `Function` | `null` | The callback for the animation of the transcriptions corresponding to the vectors being linked.
**translation** | `Function` | `null` | The callback for the animation of the translations corresponding to the vectors being linked.
**vector.mouseover** | `Object` | `undefined` | Dictionary where the animation callback for mouseover are stored using the Leaflet._id of the vectors as their key
**vector.mouseout** | `Object` | `undefined` | Dictionary where the animation callback for mouseout are stored using the Leaflet._id of the vectors as their key



### Methods

Method | Returns | Description
--- | --- | --- 
**buildingParents.span_mouseover(** span_id, text_type **)** | `this` | Function to animate the chosen span defined by the DOM span id and text_type during the buildingParents process.



### Events

None.



---


# Annotation Model Objects


These are the objects used to form and handle the components of the different Web Annotation Models.


---
## Polyanno.collections

This defines the behaviour of groups of Polyanno objects to ensure consistency and checks, especially if importing objects from an external source rather than those generated within the package.





### Usage Example


```js
// Creating a colection that can only accept Polyanno.annotation objects:

var myAnnotationCollection = new Polyanno.collections(Polyanno.annotation);

// So now if a valid annotation is added, it is added to the array:

myAnnotationCollection.add(anAnnotation);

//// --> 

// But a Polyanno.vector object is rejected:

myAnnotationCollection.add();

//// --> 

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
**type** | `Object` | Generic Javascript Object | The type of object that is to be stored in this collection, so that it can be checked.
**array** | `Array` | [] | The array that the objects are stored in.



### Methods

Method | Returns | Description
--- | --- | --- 
**on(** event **)** | `this` | Use to add event listeners for the Polyanno object.
**trigger(** event **)** | `this` | Use to trigger Polyanno events from this object.
**unbind()** | `this` | Removes all event listeners for this object.
**add(** object **)** | `this` | If the object is of the type property for htis collection then it is added to the array.
**replaceOne(** object **)** | `this` | Replaces the object in the collection with this one's id, with the object submitted.
**getById(** the_id **)** | `Object` | Returns the object in this collection with this id value.
**deleteAll()** | `this` | Empties the array property of the collection.
**getAll(** object, type, action **)** | `Array` | Returns array property for this Polyanno.collection



### Events

Event | Data | Description
--- | --- | --- 
**polyanno_created** | | Triggered when a new object has been added to the collection.
**polyanno_updating** | | Triggered when an object in this collection is being updated.
**polyanno_deleting** | | Triggered when the collection is being deleted.


---


# Annotations


These objects are the annotations as outlined and defined by the [W3C Web Annotation Model standards](http://www.w3.org/TR/annotation-model/).


---
## Polyanno.annotation



### Usage Example

```js
var myAnnotation = new Polyanno.annotation({
	body: {},
	target: [
		{}
	]
});
```



### Properties 



**Basic Annotation Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**id** | `String` | Random Number String | The unique id property used to identify annotation.
**_id** | `String` | Random Number String | The unique id property used to identify annotation.
**body** | `Object` | null | The content of the the annotation, e.g. the transcription text. MUST be defined as an Annotation SubObject as defined below.
**target** | `Array` | null | The thing(s) that the annotation is annotating e.g. the image. Each object contained MUST be defined as an Annotation SubObject as defined below.
**creator** | `Object` |  | See the Creator Annotation Object Properties below for more information.



**Annotation Creator Object Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**name** | `String` |  | The unique id property used to identify annotation.
**motivation** | `String` | "identifying" | 



**Annotation SubObject Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**format** | `String` |  | 
**language** | `Array` |  | 
**processingLanguage** | `String` |  | 
**type** | `Array` |  | An array of the types, as defined by the Web Annotation Model framework.
**textDirection** | `String` |  | MUST be one of : "auto", "ltr", "rtl".



### Methods (Singular)

Method | Returns | Description
--- | --- | --- 
**update(** options **)** | `this` | Updates the values of the Polyanno.annotation object.
**delete()** | `this` | Deletes the Polyanno.annotation object.
**getBody()** | `Object` | Returns the Polyanno object that the body property of this Polyanno.annotation is referring to.
**getTargets()** | `Array` | Returns array of the Polyanno objects that the target property of this Polyanno.annotation are referring to.
**addTargets(** targets **)** | `this` | Accepts an array of Polyanno objects and updates the target property of the annotation, automatically completing the Annotation SubObject.



### Events (Singular)

Event | Data | Description
--- | --- | --- 
**polyanno_deleting** |  | Triggered before the object is deleted.
**polyanno_deleted** |  | Triggered after the object has been deleted.
**polyanno_updating** |  | Triggered before the object's properties have been updated.
**polyanno_updated** |  | Triggered after the object's properties have been updated.


---
## Polyanno.annotations


The collection of Polyanno.annotation objects.



### Usage Example


```js

Polyanno.annotations.add(myAnnotation);

```



### Properties 

* Methods inherited from Polyanno.collections with the **type** property set to **Polyanno.annotation**.



### Methods (Plural)

* Methods inherited from Polyanno.collections

Method | Returns | Description
--- | --- | --- 
**Polyanno.getAnnotationsByTarget(** object, type, expanded **)** | `Array` | Returns an array of the Polyanno.annotation objects with the given target. If expanded is true then it returns the annotation object with the linking Polyanno objects as well.
**Polyanno.getAnnotationByBody(** object, expanded **)** | `Object` | Returns the Polyanno.annotation object with the given object as body. If expanded is true then it returns the annotation object with the linking Polyanno objects as well.



### Events (Plural)

* Events inherited from Polyanno.collections









---
## Polyanno.baseAnnotationObject


This defines the shared characteristics of objects that are bodies or targets in annotation models.



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
**@context** | `Array` | [ "http://www.w3.org/ns/anno.jsonld" ] | Context property required for JSON-LD
**type** | `Array` |  | An array of the types, as defined by the Web Annotation Model framework here...
**metadata** | `Array` |  | 
**format** | `String` |  | 
**language** | `Array` |  | 
**processingLanguage** | `String` |  | 
**textDirection** | `String` |  | MUST be one of : "auto", "ltr", "rtl".
**creator** | `Object` |  | See the Creator Annotation Object Properties below for more information.



**Annotation Creator Object Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
**name** | `String` |  | The unique id property used to identify annotation.
**motivation** | `String` | "identifying" | 



### Methods

Method | Returns | Description
--- | --- | --- 
**on(** event **)** | `this` | Use to add event listeners for the Polyanno object
**trigger(** event **)** | `this` | Use to trigger Polyanno events from this object
**unbind()** | `this` | Removes all event listeners for this object
**isAnnotationBody()** | `Object` | If this Polyanno object is the body of an annotation then the corresponding annotation object is returned.
**isAnnotationTarget(** type **)** | `Array` | If this Polyanno object is the target of annotations then the corresponding annotation objects are returned.
**getAnnosTargetingThis(** type **)** | `Array` | If this Polyanno object is the target of annotations then the Polyanno objects corresponding to the bodies of these annotations are returned.



### Events

None.




---
## Polyanno.baseTextObject


This defines the shared characteristics of objects that are bodies or targets in annotation models and are primarily of textual content.



### Properties

* Properties inherited from Polyanno.baseAnnotationObject

Property | Type | Default | Description
--- | --- | --- | --- 
**text** | `String` |  | The textual body.
**vector** | `String` | undefined | The id property of a Polyanno.vector that identifies the same area of an image as the text.
**parent** | `String` | undefined | The id property of another object of the same type that contains this text.
**voting.up** | `Number` | 0 | The number of up votes given to this object.
**voting.up** | `Number` | 0 | The number of up votes given to this object.



### Methods

* Methods inherited from Polyanno.baseAnnotationObject


### Events

* Events inherited from Polyanno.baseAnnotationObject







---


# Transcriptions



---
## Polyanno.transcription



### Usage Example

```js

var myTranscription = new Polyanno.annotation({

});

```




### Properties 

* Properties inherited from Polyanno.baseAnnotationObject
* Properties inherited from Polyanno.baseTextObject

Property | Type | Default | Description
--- | --- | --- | --- 
**translation** | `String` | undefined | The id property of the Polyanno object of "the" translation into English of this transcription.
**voting.rank** | `Number` | 0 | How this object ranks in the voting system for its "parent" translation, if one exists, compared against alternative "children". See [How It Works: Polyanno Voting](https://github.com/UoEMainLibrary/polyanno/wiki/HowItWorks#Polyanno-Voting) for more information.



### Methods (Singular)

* Methods inherited from Polyanno.baseAnnotationObject
* Methods inherited from Polyanno.baseTextObject

Method | Returns | Description
--- | --- | --- 
**update(** options **)** | `this` | Updates the values of the Polyanno.transcription object.
**delete()** | `this` | Deletes the Polyanno.transcription object.



### Events (Singular)

* Events inherited from Polyanno.baseAnnotationObject
* Events inherited from Polyanno.baseTextObject

Event | Data | Description
--- | --- | --- 
polyanno_deleting |  | Triggered before the object is deleted.
polyanno_deleted |  | Triggered after the object has been deleted.
polyanno_updating |  | Triggered before the object's properties have been updated.
polyanno_updated |  | Triggered after the object's properties have been updated.


---
##Polyanno.transcriptions


The collection of Polyanno.transcription objects.





### Usage Example

```js

Polyanno.transcriptions.findById();

```



### Methods (Plural)

* Methods inherited from Polyanno.collections



### Events (Plural)

* Events inherited from Polyanno.collections








---


# Translations

Currently the setup for Polyanno is working towards translations of the transcriptions into one single language but support for multiple languages may be implemented in the future. However, there are not yet anything strictly defining the language itself, will be application specific.

---
## Polyanno.translation





### Usage Example

```js


```



### Properties 

* Properties inherited from Polyanno.baseAnnotationObject
* Properties inherited from Polyanno.baseTextObject

Property | Type | Default | Description
--- | --- | --- | --- 
**transcription** | `String` | undefined | The id property of the Polyanno object of the transcription of the image.
**voting.rank** | `Number` | 0 | How this object ranks in the voting system for its "parent" translation, if one exists, compared against alternative "children". See [How It Works: Polyanno Voting](https://github.com/UoEMainLibrary/polyanno/wiki/HowItWorks#Polyanno-Voting) for more information.




### Methods (Singular)

* Methods inherited from Polyanno.baseAnnotationObject
* Methods inherited from Polyanno.baseTextObject

Method | Returns | Description
--- | --- | --- 
**update(** options **)** | `this` | Updates the values of the Polyanno.translation object.
**delete()** | `this` | Deletes the Polyanno.translation object.



### Events (Singular)

* Events inherited from Polyanno.baseAnnotationObject
* Events inherited from Polyanno.baseTextObject

Event | Data | Description
--- | --- | --- 
polyanno_deleting |  | Triggered before the object is deleted.
polyanno_deleted |  | Triggered after the object has been deleted.
polyanno_updating |  | Triggered before the object's properties have been updated.
polyanno_updated |  | Triggered after the object's properties have been updated.


---
##Polyanno.translations


The collection of Polyanno.translation objects.




### Usage Example

```js

```



### Methods (Plural)

* Methods inherited from Polyanno.collections


### Events (Plural)

* Events inherited from Polyanno.collections




---

# Vectors


The vectors are the shapes that select the region of the image containing the text. They are created and defined through the Leaflet Draw package but for the purposes of linking them consistently in the annotation models they can be handled as Polyanno objects, that are "notGeoJSONs" (the basic GeoJSON structure but with the term "not" appended to the beginning of the fields due to the lack of support for GeoJSONs using a simple coordinate system) with additional properties added.


---
## Polyanno.vector



### Usage Example

```js


```




### Properties 

* Properties inherited from Polyanno.baseAnnotationObject

Property | Type | Default | Description
--- | --- | --- | --- 
notFeature | `notFeature Object` | | See the properties of the notFeature Object below.
coordinates | `Array` | [] | The coordinates of the polygon as defined in the GeoJSON format.
OCD | `Array` | [] | An array of the coordinate arrays of the polygons that make up the Optimal Convex Decomposition breakdown of the vector shape if it is not fully convex.
parent | `String` | undefined | The id property of the next largest shape vector to contain this one inside, if it exists.
transcription_fragment | `String` | undefined | The id property of the transcription of the area of the image covered by this vector, if it exists.
translation_fragment | `String` | undefined | The id property of "the" translation into English of the area of the image covered by this vector, if it exists.
layer | `String` | undefined | The id of the Leaflet layer defining the vector shape.
coordinates | `Array` | undefined | Alternative method of accessing the coordinate information.



**Properties of the notFeature Object**

Property | Type | Default | Description
--- | --- | --- | --- 
notType | `String` | "Feature" | The type of GeoJSON format.
notGeometry | `Object` | {  notType: "Polygon" } | The Geometry object as defined by the GeoJSON format.
notCrs | `Object` | {  notType: "name",  notProperties: "L.CRS.Simple" } | The Coordinate reference system used by Leaflet to define the location of the vectors relative to the IIIF image.



### Methods (Singular)

* Methods inherited from Polyanno.baseAnnotationObject


### Events (Singular)

* Events inherited from Polyanno.baseAnnotationObject

Event | Data | Description
--- | --- | --- 
polyanno_deleting |  | Triggered before the object is deleted.
polyanno_deleted |  | Triggered after the object has been deleted.
polyanno_updating |  | Triggered before the object's properties have been updated.
polyanno_updated |  | Triggered after the object's properties have been updated.


---


## Polyanno.vectors



### Usage Example

```js

```




### Methods (Plural)

* Methods inherited from Polyanno.collections


### Events (Plural)

* Events inherited from Polyanno.collections



---

# UI Objects

---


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






---

# Processes

---


These are the objects that are used to handle the processes to build and devlop the annotation models.





---
## Polyanno.textBox


This handles the process of generating a new text annotation component through use of a textbox.




### Usage Example

```js

```




### Methods

* Methods inherited from Polyanno.collections

Method | Returns | Description
--- | --- | --- 
**new(** editor **)** | `this` | Finds the relevant information and builds the annotation model components for the new text.





---
## Polyanno.textHighlighting


These are the properties used in the process of textHighlighting - when the user selects text within a transcription or translation in order to offer an alternative.



### Usage Example

```js

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
selected | `Selection Object` | null | The [JavaScript Selection Object](https://developer.mozilla.org/en-US/docs/Web/API/Selection) of the text that has been highlighted by the user.
DOM | `DOM` | null | The HTML object, normally a span, wrapped around just the highlighted text.
parentDOM | `DOM` | null | The HTML object, normally a span, wrapped around the text containing the highlighted text's DOM.
oldContent | `String` | null | The original text content inside the highlighted text location.
newContent | `String` | null | The new text content to replace the original in the highlighted text location
DOMid | `String` | null | The id of the textHighlighting.DOM object.
URI | `String` | null | The URI generated from the Polyanno.urls, setup storage options, and the DOMid - to be used as the id in the Polyanno.baseTextObject.
fragment | `String` | null | The formatted string version of the selected object.







### Methods


Method | Returns | Description
--- | --- | --- 
**getSelected()** | `Selection Object` | Identifies and returns the text the user has selected.
**findSpanClass(** startParentClass **)** | `String` | Identifies and returns the relevant HTML DOM classes to be used for hte span enclosing the selected text.
**strangeTrimmingFunction(** text **)** | `String` | Formats the Selection object into an appropriate String.
**menu.newText()** | `this` | Sets up the event listeners to trigger the relevant menus for the text currently selected and under consideration.
**menu.oldText()** | `this` | Sets up the event listeners to trigger the relevant menus for the text currently selected once the user has confirmed the need to isolate it to add more information.
**setOESC(** outerElementHTML, previousSpanContent, previousSpan **)** | `String` | Generates the first part of the HTML string of the new elements to wrap around the selected text.
**setOEEC(** outerElementHTML, nextSpanContent, nextSpan **)** | `String` | Generates the end part of the HTML string of the new elements to wrap around the selected text.
**extractProperties(** selection, classCheck **)** | `this` | Identifies and generates all the relevant metadata and properties to build the annotation model(s) around the selected text.
**new(** base **)** | `this` | Creates the annotation model components for the selected text.




---
## Polyanno.connectingEquals


This handles the information relating to the process of adding existing Polyanno objects as bodies and targets to annotation models, typically by drawing the shared canvas vector for an existing textual object.




### Usage Example

```js

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
status | `Boolean` | false | If true then the process is live.
type | `String` | undefined | Type of textual object currently being handled e.g. "transcription".
parent_anno | `String` | undefined | The id of the parent of the textual annotation being handled, if it exists.
parent_vector | `String` | undefined | The id of the parent of the vector being handled, if it exists.
siblings | `Array` | undefined | The array of all the Polyanno objects that also bodies of the same annotation model as the object currrently being handled.
vector | `String` | undefined | The vector that has been selected to link to the current textual object being handled.
leafletControl | `Leaflet Draw Control Object` | | Defining the control options allowed whilst the process is live






---
## Polyanno.buildingParents


This handles the process of linking vectors to identify or create a common parent and annotation model target. In the UI this is normally done by selecting the shapes in order of the text reading, then the common parent shape and text annotations are automatically generated by the Polyanno package.




### Usage Example

```js

```



### Properties

Property | Type | Default | Description
--- | --- | --- | --- 
status | `Boolean` | false | If true then the process is live.
vectors | `Array` | [] | The vectors being linked together in order.
transcriptions | `Array` | [] | The transcriptions being linked together in order.
translations | `Array` | [] | The translations being linked together in order.
parent | `Object` |  | See the parent object properties below.
vector | `Object` |  | See the vector object properties below.
annos | `Object` |  | See the anno object properties below.
numbers | `Object` |  | See the numbers object properties below.


**Parent Object Properties**

Property | Type | Default | Description
--- | --- | --- | --- 
vectors | `` | false | The new vector parent generated.
transcriptions | `` | false | The new transcription parent generated.
translations | `` | false | The new translation parent generated.







### Methods

Method | Returns | Description
--- | --- | --- 
**btn_events()** | `this` | Sets up listeners for the buttons needed to activate and interact with the buildingParents process.
**activated()** | `this` | Enables the buildingParents process.
**deactivated()** | `this` | Disables the buildingParents process.
**listeners()** | `this` | Sets up event listeners active whilst the buildingParents process is undergoing.
**clicked(** vector **)** | `this` | Implements result of a shape being selected whilst the buildingParents process is undergoing.
**submitted(** vector **)** | `this` | Triggered when the user submits the final children selection.
**addParentLayer()** | `this` | Adds the new parent vector to the Leaflet map.
**vector.calculateNewParent(** shape1, shape2, merge_array **)** | `Array` | Function to calculate the suggested coordinates for the new parent vector.
**vector.new(** shapeToCopy **)** | `this` | Starts building the new suggested parent annotation model vector components given the first child vector to be included.
**vector.update(** temp_shape_layer, new_vec_layer, merge_array **)** | `this` | Updates the suggested annotation model components to include the new child vector selected.
**vector.remove(** vec_removed, merge_shape **)** | `this` | Updates the suggested annotation model components to remove the child vector selected.
**vector.submitted(** merged_vector **)** | `this` | Develops and implements the final parent vector annotation model components built.
**numbers.add(** new_vec, number **)** | `this` | Updates the number labels of the ordering of the child vectors to include the new child vector selected.
**numbers.remove(** vec_removed, merge_array, array_index **)** | `this` | Updates the number labels of the ordering of the child vectors to remove the child vector selected.
**numbers.rearrange(** old_array_index, new_array_index **)** | `this` | Rearranges the numbers to accomodate for changes.
**annos.addSpan(** this_json, text_type **)** | `this` | Adds the text components of the annotation models of the new child included to the suggested parent model texts.
**annos.addJSON(** new_vec, textType **)** | `this` | Adds the text components of the annotation models of the new child included to the suggested parent model texts.
**annos.addText(** merged_vector, textType **)** | `this` | Adds the text components of the annotation models of the new child included to the suggested parent model texts.
**annos.add(** new_vector **)** | `this` | Adds the text components of the annotation models of the new child included to the suggested parent model texts.
**annos.remove(** vectorRemoved **)** | `this` | Removes the text components of the annotation models of the child included from the suggested parent model texts.
**annos.removeText(** text_type, children_array, vec **)** | `this` | Removes the text components of the annotation models of the child included from the suggested parent model texts.
**annos.updateChildren(** merged_vector, merged_text, textType **)** | `this` | Updates the children text components of the annotation models to include information about the new parent components generated.
**annos.submitted(** merged_vector **)** | `this` | Triggered once the user has confirmed the final parent, and starts necessary relevant processes.





