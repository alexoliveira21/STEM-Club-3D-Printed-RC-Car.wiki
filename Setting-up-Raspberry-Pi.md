Instructions on setting up your raspberry pi for this project.

## Raspberry Pi
- Flash an SD card and setup the raspian operating system 
- Update and upgrade system:
  ```
  sudo apt-get update
  sudo apt-get upgrade
  ```
- Install python basics:
  ```
  sudo apt-get install build-essential python-dev python-distlib python-setuptools python-pip python-wheel libzmq-dev libgdal-dev
  sudo apt install python3-dev python3-pip
  ```
- Enable Camera, SSH, I2C:
  ```
  sudo raspi-config
  ```
  - Scroll to interface options and enable Camera, SSH, I2C
  
### Required libraries for this project:
  - **_Numpy:_**
    ```
    sudo apt install libatlas-base-dev
    sudo pip install numpy
    ```
  - **_Pandas:_**
    ```
    sudo apt-get install python-pandas
    ```
  - **_Tensorflow (AI):_**
    ```
    sudo pip3 install tensorflow
    ```
  - **_H5PY (AI model):_**
    ```
    sudo apt-get install libhdf5-serial-dev
    sudo pip install h5py
    ```
  - **_Keras (AI):_**
    ```
    sudo pip install pillow
    sudo pip install keras
    ```
  - **_Flask and Flask-Cors (Web Server):_**
    ```
    sudo pip install flask
    sudo  pip install -U flask-cors
    ```
  - **_Picamera:_**
    ```
    sudo apt-get install python-picamera python3-picamera
    ```
  - **_Servo and PCA9685_** (included in Sunfounder_PCA9685 folder) 
  - **_OPENCV_** (Process to download below)
  
## Installing OPENCV:
  - make sure you "expand file system" to include all available space on your sd card:
      ```
      sudo raspi-config
      ``` 
    - go to Advanced Options and then select Expand Filesystem
    - enter the following to make sure you are using the entire SD card capacity
      ```
      df -h
      ```
  - Update System:
    ```
    sudo apt-get update && sudo apt-get upgrade
    ```
  - Install developer tools:
    ```
    sudo apt-get install build-essential cmake unzip pkg-config
    ```
  - Install image and video libraries (**_critical_**):
    ```
    sudo apt-get install libjpeg-dev libpng-dev libtiff-dev
    sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
    sudo apt-get install libxvidcore-dev libx264-dev
    ```
  - Install GTK (graphical user interface):
    ```
    sudo apt-get install libgtk-3-dev
    ```
  - The following will reduce warnings:
    ```
    sudo apt-get install libcanberra-gtk*
    ```
  - Install:
    ```
    sudo apt-get install libatlas-base-dev gfortran
    sudo apt-get install python3-dev
    ```
**Download OpenCV**     
  - Download OpenCV and OpenCV Contrib:
    ```
    cd ~
    wget -O opencv.zip https://github.com/opencv/opencv/archive/4.0.0.zip
    wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.0.0.zip
    ``` 
  - Unzip them:
    ```
    unzip opencv.zip
    unzip opencv_contrib.zip
    ```
  - Rename Directories:
    ```
    mv opencv-4.0.0 opencv
    mv opencv_contrib-4.0.0 opencv_contrib
    ```
**Setup Virtual Environment**
  - Install Pip:
    ```
    wget https://bootstrap.pypa.io/get-pip.py
    sudo python3 get-pip.py
    ```
  - Install Virtual Environments libraries:
    ```
    sudo pip install virtualenv virtualenvwrapper
    sudo rm -rf ~/get-pip.py ~/.cache/pip
    ```
  - Append some lines from ~/.profile:
    ```
    echo -e "\n# virtualenv and virtualenvwrapper" >> ~/.profile
    echo "export WORKON_HOME=$HOME/.virtualenvs" >> ~/.profile
    echo "export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3" >> ~/.profile
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.profile
    ```
  - Source the ~/.profile file:
    ```
    source ~/.profile
    ```
**Create an OpenCV environment:**
  - Create a virtual environment named cv:
    ```
    mkvirtualenv cv -p python3
    ```
  - Go into virtual environment:
    ```
    workon cv
    ```
    - If successful you should see: `(cv) pi@raspberrypi:~ $`
  - Install numpy in environment:
    ```
    pip install numpy
    ```
**CMake and compile OpenCV 4**
  - Navigate to open cv and make a build directory:
    ```
    cd ~/opencv
    mkdir build
    cd build
    ```
  - Run CMake to configure the build:
    ```
    cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
    -D ENABLE_NEON=ON \
    -D ENABLE_VFPV3=ON \
    -D BUILD_TESTS=OFF \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D INSTALL_PYTHON_EXAMPLES=OFF \
    -D BUILD_EXAMPLES=OFF ..
    ```
  - Your Output should look like this:
 ![](https://www.pyimagesearch.com/wp-content/uploads/2018/08/install-opencv4-rpi-cmake.jpg)
  - Ensure that the Interpreter  points to the correct Python 3 binary and that numpy points to our NumPy package which is installed inside the virtual environment.
**Increase swap space on raspberry so that it doesn't hang while compiling OpenCV**
  - Open Swap file:
    ```
    sudo nano /etc/dphys-swapfile
    ```
  - Edit the CONF_SWAPSIZE variable:
    ```
    # CONF_SWAPSIZE=100
    CONF_SWAPSIZE=2048
    ```
  - Restart the swap service
    ```
    sudo /etc/init.d/dphys-swapfile stop
    sudo /etc/init.d/dphys-swapfile start
    ```
 **Compile OpenCV**
  - Compile:
    ```
    make -j4
    ```
    -  If you have compile errors or your Raspberry Pi hangs/freezes you can try without the -j4  switch which can eliminate race conditions.
    - make sure it compiled with no errors
  - Install OpenCV:
    ```
    sudo make install
    sudo ldconfig
    ```
  - Change the Swap File back to what it was:
    ```
    sudo nano /etc/dphys-swapfile
    ```
    ```
    CONF_SWAPSIZE=100
    # CONF_SWAPSIZE=2048
    ```
**_Link OpenCV to python virtual environment_**
  - Create a symbolic link from the OpenCV install in the system site-packages  directory to our virtual environment:
    ```
    cd ~/.virtualenvs/cv/lib/python3.5/site-packages/
    ln -s /usr/local/python/cv2/python-3.5/cv2.cpython-35m-arm-linux-gnueabihf.so cv2.so
    cd ~
    ```
    - This step is **_CRITICAL_**. Using Tab complete is recommended
**Test OpenCV**
  - Test that everything works good by going to virtual environment and running python:
    ```
    workon cv
    python 
    ```
  - Import cv2:
    ```
    import cv2
    cv2.__version__
    exit()
    ```
<h3>All Done! Congrats!</h3