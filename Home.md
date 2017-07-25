![University of Edinburgh Polyanno](https://github.com/UoEMainLibrary/polyanno/wiki/polyannoFullLogoLowRes.png)

# polyanno
Package to develop crowd sourced transcription and translations of images!


## Introduction

The Polyanno package is designed to allow anyone to develop a lightweight, modular web design for easy crowd sourcing of transcriptions and translations of digitised images, with support for input across a large variety of languages and formats.

### Basic Examples


<script async src="//jsfiddle.net/BluePigeons/mtbwbsty/embed/result/"></script>

```
	<div data-role="main" class="ui-content">
	<div id="main page" class="container polyanno-page-body">

		<div class="row" id="polyanno-top-bar">
			<!-- The minimising bar with keyboard buttons go here-->
		</div>

		<div class="row" id="polyanno-page-body">
			<!-- Image Viewer Panel -->
			<!-- Editor Boxes go here -->
		</div>

	</div>
	</div>
```



```

imageSelected = "http://images.is.ed.ac.uk/luna/servlet/iiif/UoEwmm~2~2~77099~164515/info.json";

var polyanno_setup_options = {
  "highlighting": true,
  "minimising": true,
  "voting": true
};

polyanno_setup(polyanno_setup_options);


```


---

# How It Works


---
## Polyanno Objects


> At a glance, the format of handling and generating the different Polyanno objects may appear unecessarily elaborate but it has been done for compatibility and interoperability pruposes. This section is here for those interested in understanding that better.



The [W3C Web Annotation Model](http://www.w3.org/TR/annotation-model/) is a standard designed to ensure that everyone's annotations, such as transcriptions, translations, or comments, are all defined consistently across the internet so that the relationships are more easily understood by computers, and so that people can swap and share the information without breaking each others' codes.

The standard asks that for the annotation relationships that exist, you generate a JSON file, ideally with a unique URL for an `id`, that points to the thing being annotated (the `body` property) and the thing that is doing the annotating (the `target` property).

![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/WebAnnotationModelBasicDiagram.gif)

*A diagram of an annotation file*


In order to comply with this, Polyanno breaks down the different annotation components involved with the transcription and translation of an image:


![Generic components](https://github.com/UoEMainLibrary/polyanno/wiki/images/PolyannoAnnoComponentsGeneral.gif)

*A diagram of typical components involved with a Polyanno annotation model*

Polyanno generates annotation JSONs defining firstly, that the shapes drawn around text on the image (known as vectors) are annotations of the image:


![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/AnnotationModel2.gif)

*Diagram of the annotation model structure of the shapes to the image*


Then defining the textual components (assumed to be transcriptions and translations) to be annotations of the shapes, and the specific regions of the image (defined through the IIIF format):


![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/AnnotationMapping1.gif)

*Diagram of the annotation model structure of the text to the image regions and shapes*


Finally also defining components that are inside (smaller than and fully enclosed by) other components as annotations of, sometimes informally referred to as "children" of, the outside, "parent", components. For example shapes inside other shapes, or sentences inside paragraphs.


![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/AnnotationMapping16.gif)

*Diagram of the annotation model structure of the hierarchy or granularity of the components*


For a given image handled by Polyanno, there may be various different components that are bodies and/or targets, and various annotation files defining their relationships:


![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/AnnotationMapping12.gif)

*Diagram showing the annotation model components involved with one image*


In this documentation, a **single annotation model** refers to *all the components involved in a single annotation file including the annotation file itself.*

Therefore multiple, adjacent, independent annotation models may be present for a single image:


![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/PolyannoAnno8.gif)

*Diagram showing multiple independent adjacent annotation models for one image*


Within the Polyanno UI, there exist individual boxes on screen for each different process of generating or updating models, for example a box to type a new transcription. 

**Polyanno editors** are objects not involved in the model but used within the application `to contain both the information about these HTML boxes within the UI, and the other information involved with that annotation model`, such as the vector that the new transcription is annotating and the annotation JSON defining this.

![Annotation models](https://github.com/UoEMainLibrary/polyanno/wiki/images/NewTranscriptionEditorOpen.png)

*The Polyanno UI with a box open to allow the creation of a new transcription component - the information about this and the model it is handling will be defined in a Polyanno.editor object*


Similarly to prevent unnecessary repetitive retrieval of models and their components throughout processes, especially when the user may not commit to this information, `when a process is live the models handled are temporarily stored` in **Polyanno.selected** object properties.


---
## Polyanno Processes


To interact with and contribute to the annotation models, there are various processes within Polyanno.


---
### REST API


The Polyanno objects can be used to import and export information compliant with the relevant standards outlined in this documentation by using AJAX to move from the client side.


---
### Drawing New Shapes For New Models


Through the Leaflet Draw plugin tools, users can draw new shapes on the image to select regions of text. The shape tools enabled by default are rectangles and polygons.

However new shapes MUST be independent to other existing shape's annotation models on the page 
i.e. the shapes MUST NOT:
* overlap with other existing shapes
* contain other existing smaller shapes inside
* be inside other existing larger shapes


To add new shapes to other existing annotation models, the [buildingParents](#) or [connectingEquals](#) processes must be used instead.


---
### buildingParents



---
### connectingEquals



---
### textHighlighting





