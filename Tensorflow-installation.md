<p align="center">March 2017
<br>PXL University College
<br>Maarten Bloemen (Junior)</p>

### **Installing Tensorflow (CPU only):**
1. Open a terminal<br>-> type: `$ pip install tensorflow`
2. **OPTIONAL** If step 1 failed:<br>Open a terminal<br>-> type: `$ sudo pip  install --upgrade TF_PYTHON_URL`
<br> you can find the TF_PYTHON_URL [here](https://www.tensorflow.org/install/install_linux#TF_PYTHON_URL)
3. Verify the installation:
* Open PyCharm or another Python editor<br>-> type the following in a Python file:
	```python
	import tensorflow as tf
	hello = tf.constant('Hello, TensorFlow!')
	sess = tf.Session()
	print(sess.run(hello))
	```
* If the system outputs the following the installation was succesfull
  * `Hello, TensorFlow!`

### **Instaling Tensorflow (with GPU support):**

1. Installing Nvidia drivers:

     1. Open settings<br>-> Software & updates<br>-> Additional drivers<br>-> choose option "Using Nvidia binary driver - version xxx.xx…"<br>-> click apply changes

     2. Open a terminal<br>-> type: `$ nvidia-settings`</br>-> click tab "PRIME profiles"<br>-> make sure Nvidia GPU is selected

2. Verify your Nvidia GPU is CUDA compatible:

     1. [https://developer.nvidia.com/cuda-gpus](https://developer.nvidia.com/cuda-gpus)<br>-> Check if your GPU is listed on this link and make sure it has CUDA Compute Capability 3.0 or higher.

3. Verify your PC has GCC installed:

     1. Open a terminal<br>-> type: `$ gcc --version`

     2. If an error message appears<br>-> type: `$ sudo apt-get install g++-5`

4. Verify the System has the Correct Kernel Headers and Development Packages Installed:

     1. Open a terminal<br>-> type: `$ sudo apt-get install linux-headers-$(uname -r)`<br>-> this installs the latest Kernel Headers and Development Packages on Ubuntu

5. Installing CUDA:

     1. Download CUDA dev toolkit here: [https://developer.nvidia.com/cuda-80-download-archive](https://developer.nvidia.com/cuda-80-download-archive)</br>-> LINUX<br>-> X86_64<br>-> Ubuntu<br>-> 14.04 or 16.04<br>-> deb (network)

     2. Download the file

     3. Run the Commands given beneath the download, for example:

         1. `$ sudo dpkg -i cuda-repo-ubuntu1404_8.0.61-1_amd64.deb`

         2. `$ sudo apt-get update`

         3. `$ sudo apt-get install cuda-8-0 `
6. Environment setup:

     1. Add CUDA to PATH variable:
	     1. Open a terminal<br>-> type: `$ gedit .bash_exports` 
	     2. Add the following line: `export PATH=/usr/local/cuda-8.0/bin${PATH:+:${PATH}}`<br>-> save and exit
	     3. In a terminal<br>-> type: `$ gedit .bashrc`
	     4. Add the following to the file: 
	```bash
	if [ -f ~/.bash_exports ]; then
	. ~/.bash_exports
	fi
	```
	
     2. Add CUDA to LD_LIBRARY_PATH variable:

         1. 64 bit system<br>-> open a terminal<br>-> type: `$ gedit .bash_exports`<br>-> add the following line: `export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH`<br>-> save and exit

         2. 32 bit system -> open a terminal<br>-> type: `$ gedit .bash_exports`<br>-> add the following line:  `export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH`<br>-> save and exit
7. Installing cuDNN (NVIDIA CUDA® Deep Neural Network library):

     1. Go to: [https://developer.nvidia.com/cudnn](https://developer.nvidia.com/cudnn) and create a free account

     2. When you have an account go to: [https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download)<br>-> click: "I Agree To the Terms of the cuDNN Software License Agreement"<br>-> click "Download cuDNN v5.1 (Jan 20, 2017), for CUDA 8.0"<br>-> click "cuDNN v5.1 Library for Linux"<br>-> a file will download

     3. Extract the downloaded file to a location on your PC<br>-> open a terminal<br>-> type: `$ gedit .bash_exports`<br>-> add the following line:  `export LD_LIBRARY_PATH=/home/maarten/Programs/cuda/lib64:$LD_LIBRARY_PATH` **(Change the path with the path where you extracted the folder)**<br>-> save and exit

8. Installing libcupti-dev:

     1. open a terminal<br>-> type: `$ sudo apt-get install libcupti-dev`

9. Installing Tensorflow (Python pip):

     1. Open a terminal<br>-> type: `$ sudo pip install --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.0.1-cp27-none-linux_x86_64.whl`

         1. If you don't have pip<br>-> open a terminal</br>-> type: `$ sudo apt-get install python-pip python-dev`

         2. Then rerun the pip install

10. Validate Tensorflow installation:

     1. Open PyCharm or another Python editor<br>-> type the following in a Python file:
	```python
	import tensorflow as tf
	hello = tf.constant('Hello, TensorFlow!')
	sess = tf.Session(config=tf.ConfigProto(log_device_placement=True))
	print(sess.run(hello))
	```
	 2. If you get something like the following output you're good
	     <div style="text-align:center"><img src ="https://github.com/PXL-IT/FocusVisionTensorFlowTheBeginning/blob/master/Images/tf_output.png" /></div>