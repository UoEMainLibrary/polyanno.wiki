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


