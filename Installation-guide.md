Requirement : 

- **[Python 3](https://www.python.org/download/releases/3.0/)**
- **[pip3](https://pip.pypa.io/en/latest/installing/)**
- **[Arduino Software](https://www.arduino.cc/en/Main/Software)** 

## Board installation 

First of all, we have to load Exode on the device.

1. Download [ExodeArduinoCore](https://github.com/sne3ks/ExodeArduinoCore) sources 
     **or** ```git clone https://github.com/sne3ks/ExodeArduinoCore.git```

2. Open Arduino Software.

3. Open ```ExodeArduinoCore\main\main.ino```, verify and load the code on your board

## Basic installation

1. simple ```sudo pip3 install Exode```

## Kivy installation 

Since Exode use Kivy for it's Graphic User Interface, you need to install kivy to be able to use GUI.

#### OSX with [homebrew](http://brew.sh/)

1. Install the requirements using homebrew:

```$ brew install sdl2 sdl2_image sdl2_ttf sdl2_mixer gstreamer```

2. Install cython 0.23 and kivy using pip (make sure to set the env variable USE_OSX_FRAMEWORKS=0, command varies by shell):

```
$ pip3 install -I Cython==0.23
$ USE_OSX_FRAMEWORKS=0 pip3 install kiv
```
#### Linux Ubuntu (for other distributions, please follow this [link](https://kivy.org/docs/installation/installation-linux.html))

```
$ sudo add-apt-repository ppa:kivy-team/kivy
$ sudo apt-get update
$ sudo apt-get install python3-kivy
```

#### Windows

```
python3 -m pip3 install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew
python3 -m pip3 install kivy.deps.gstreamer --extra-index-url https://kivy.org/downloads/packages/simple/
python3 -m pip3 install kivy
```
