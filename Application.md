# Introduction

The facial decoration is a real-time face detection and instant beautification application based on Raspberry Pi. In order to perform simple beauty functions, it can automatically and accurately identify the user's facial features. Then they can use whitening and dermabrasion functions to get flawless skin and put cute stickers on their face. Besides, this application has a series of filters, which could be selected when taking selfies or live streaming.
# How to use

## Stand-alone Application
If you want to quickly download and run our project, simply use the script we provide:.
```
bash <(curl -s -S -L https://raw.githubusercontent.com/RTEP-zero-to-one/FacialDecoration/main/run_application.sh)
```

This installation is currently only available for **Linux** machines. We have tested our software on

- Ubuntu 20.04 LTS with x86_64
- Raspberry Pi 4B with Raspberry Pi OS

## Build Application Manually
1. Clone this repository
```
git clone https://github.com/RTEP-zero-to-one/FacialDecoration.git
```
2. Install Dependency with Script (Installation of Qt and OpenCV may consume a lot of time)
```
cd FacialDecoration && sh install_dependency.sh
```
3. Build the Application
```
sh build.sh
```
4. Run the Application
```
./FacialDecoration
```

## Run Test
1. Finish step 1~3 in Build Application
2. Change **UnitTest** file path to $ProjectRootDir, because the resource files are not compiled with CMake and they are not in build directory.
```
cp build/UnitTest .
```
3. Run UnitTest
```
./UnitTest
```

## Display

<img src=https://github.com/RTEP-zero-to-one/FacialDecoration/blob/main/assets/display.png width="800"/>