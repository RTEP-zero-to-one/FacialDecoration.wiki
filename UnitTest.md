# Unit Test

We use GoogleTest-1.11.0 as the test framework and deploy Github Action to check cmake configuration. Considering the setup of Qt and OpenCV is very time consuming and Github Action can't persistent compilation environment, which contributes to each action is very time consuming. Thus, we use Docker Container(xeonhis/rtep_dev:qt) as Github Action running environment, containing setup of Qt5, OpenCV4 and GoogleTest framework.

Here is the test result of the filters.

### ORIGINAL PICTURE
![test](https://user-images.githubusercontent.com/97854168/163824724-0d322436-3929-48bf-85bb-c90fd4c7c82a.jpg)

### OLDFATION
![OLDFASHION](https://user-images.githubusercontent.com/97854168/163824890-b492291f-42a5-424c-81c5-e496ef15768d.jpg)

### SKETCH
![SKETCH](https://user-images.githubusercontent.com/97854168/163825007-f22edba1-edb7-481f-ab02-05276bab9bd2.jpg)

### COMICBOOK
![COMICBOOK](https://user-images.githubusercontent.com/97854168/163825177-eff4349a-bc5c-4c22-be33-fec928308f44.jpg)

### EMBOSSING
![EMBOSSING](https://user-images.githubusercontent.com/97854168/163825246-589de1b7-4ad3-420f-9939-add9a0844ca2.jpg)

### FANTASY
![FANTASY](https://user-images.githubusercontent.com/97854168/163825347-3d168a10-e8f2-4d90-a2e1-ce8fad11fe91.jpg)

### WIND
![WIND](https://user-images.githubusercontent.com/97854168/163825431-59c05125-dd04-4e87-9e67-b0882cd0d8dc.jpg)
