# Program Structure 
The implementation of the project is divided into roughly three parts, namely image algorithm design, UI design, and testing modules. 
The brief introduction of each module is as follows.
# Algorithm Design
The use flow of the image processing algorithm is shown in the following figure：
From the specific implementation of the algorithm, the project contains the following .cpp files and .h files.
| function name | Content |
|-----|-----|
| `cascade.h` | Head file of cascade.cpp |
| `cascade.cpp` | Including the function to load the cascade classifiers. |
| `face_detect.h` | Head file of face_detect.cpp |
| `face_detect.cpp` | Including the function to get face ROI and mouth ROI and the functions used to complete sticker function |
| `img_process.h` | Head file of img_process.cpp |
| `img_process.cpp` | Including all the filter function and whitening function and microdermabrasion function |
| `global_variable.h` | Including some extern variables and pre definitions |
# GUI Design 
# UnitTest
We use [GoogleTest-1.11.0](https://github.com/google/googletest) as the test framework and deploy [Github Action](https://github.com/RTEP-zero-to-one/FacialDecoration/blob/main/.github/workflows/compileTest.yml) to check cmake configuration. Considering the setup of Qt and OpenCV is very time consuming and Github Action can't persistent compilation environment, which contributes to each action is very time consuming. Thus, we use Docker Container(xeonhis/rtep_dev:qt) as Github Action running environment, containing setup of Qt5, OpenCV4 and GoogleTest framework.