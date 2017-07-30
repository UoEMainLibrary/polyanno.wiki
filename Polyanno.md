---


![University of Edinburgh Polyanno](https://github.com/UoEMainLibrary/polyanno/wiki/images/polyannoFullLogoLowRes.png)


# Polyanno API Objects


---


This documentation covers the objects, their properties, methods, and events that are used within the Polyanno package. 

The package was originally only being designed specifically for use by the University of Edinburgh's website before the decision was made to share it as an API, so there are still general global variables listed within the package leftover from the development process. Things are slowly being restructured to be exposed and formatted for ease of use by other developers but this documentation will only provide information about the variables that have been moved under the Polyanno object (so used through use of Polyanno.variable_name format). Please be patient during this process!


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
*  [Translations](#Translations)a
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



