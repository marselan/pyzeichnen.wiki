### **PyZeichnen**, a basic 3D rendering engine in Python 3.


[[https://github.com/marselan/pyzeichnen/blob/master/chair.png]]


### Description
This is a basic 3D rendering engine implemented in Python3. The scenes were created in Blender and exported as .obj files (WaveFront geometry format). Currently is under development. To solve the visibility problem, it uses the painter's algorithm, which I'm going to replace it for the Newell's algorithm, which deals with the overlapping of polygons in a better way. Also, I'm going to replace the current shading algorithm with the Phong reflection model. Once finished, the final step is to port the implementation to Swift, in order to use it in iOS and Mac OS.


### Steps to follow to install and run the app:

It is recommended to create an environment. You can use venv for example, like this:

**python3 -m venv pyzenv**

Then, activate the env:

**source pyzenv/bin/activate**

If necessary, upgrade the version of pip:

**python3 -m pip install --upgrade pip**

Then, install the following packages:

**python3 -m pip install pywavefront**

**python3 -m pip install matplotlib**

and that's it!
run the main.py script:

**python3 main.py**

If you are running the scripts in a new MacBook with the M1 silicon processor, take into account that not all packages work properly in these
new machines yet. If you use one of these devices and experience some problems during the installation of the packages, please drop me a line
to marselan at gmail, and I'll try to help you. Thanks!





