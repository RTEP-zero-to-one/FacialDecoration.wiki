# Program Structure 
The implementation of the project is divided into roughly three parts, namely image algorithm design, UI design, and testing modules. 
The brief introduction of each module is as follows.
# Algorithm Design
The use flow of the image processing algorithm is shown in the following figure：
<div align=center><img src= https://github.com/RTEP-zero-to-one/FacialDecoration/blob/main/assets/sequence.png /></div>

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
## img_process.cpp
| functions | Content |
|-----|-----|
| `Mat filter(Mat& src, int style_num)` | Do filter to the src(filter mode is chosen by style_num) |
| `Mat whiteFace(const Mat& src);` | Do whitening to src|
| `Mat faceBlur(const Mat& src);` | Do microdermabrasion to src|
## face_detect.cpp
| function name | Content |
|-----|-----|
| `bool faceDetect(const Mat& src, CascadeClassifier& cascade)` | Get the faceROI and keep it in `Detect` class|
| `bool eyeDetect(const Mat& src, CascadeClassifier& cascade)` |Get the eyeROI and keep it in `Detect` class |
| `Mat transform(const Mat& res)` | Transform the original sticker picture to a new size and angle according to the angle calculated by eyes location |
| `Mat decorate(const Mat& src, const Mat& res)` | Do boundary check and do stick function |
| `bool getAngle(const Mat& src)` | Obtain the position of the human eye in the picture through human eye detection and pixel statistics |

# GUI Design 
# UnitTest
We use [GoogleTest-1.11.0](https://github.com/google/googletest) as the test framework and deploy [Github Action](https://github.com/RTEP-zero-to-one/FacialDecoration/blob/main/.github/workflows/compileTest.yml) to check cmake configuration. Considering the setup of Qt and OpenCV is very time consuming and Github Action can't persistent compilation environment, which contributes to each action is very time consuming. Thus, we use Docker Container(xeonhis/rtep_dev:qt) as Github Action running environment, containing setup of Qt5, OpenCV4 and GoogleTest framework.