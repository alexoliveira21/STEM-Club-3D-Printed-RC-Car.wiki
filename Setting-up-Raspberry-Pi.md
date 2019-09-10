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
    - Simply clone or download the files on this repository onto your Raspberry Pi
  - **_OpenCV 4_**:
    - Click [here](https://github.com/alexoliveira21/autonomour-rc-car/wiki/Installing-OpenCV-4-on-Raspberry) for a guide to install OpenCV 4 on your Raspberry Pi
  