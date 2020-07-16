# Welcome to the xavier-nx-dev wiki!
## Documenting the setup of the NVIDIA Jetson Xavier NX Developer Kit

### Step 1 - Purchase a NVIDIA Jetson Xavier NX [Developer Kit](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-xavier-nx/?ncid=pa-srch-goog-36358&gclid=EAIaIQobChMIzN7RganD6gIVkonICh1_ZgQ2EAAYASAAEgIdF_D_BwE#cid=em02_pa-srch-goog_en-us), [SanDisk MobileMate](https://www.amazon.com/SanDisk-MobileMate-microSD-Card-Reader/dp/B07G5JV2B5), as well as a Micro SD Card.

### Step 2 - Unbox the NVIDIA Jetson Xavier NX Developer Kit
![](https://github.com/mzibitsker/xavier-nx-dev/blob/master/IMG_4140.jpg) 

* Attach a [USB Bus](https://www.amazon.com/gp/product/B00DQFGH80/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* Connect a [Logitech C920S HD Pro Webcam](https://www.amazon.com/gp/product/B07K95WFWM/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* Connect an [Adafruit touch screen (HDMI Backpack)](https://www.amazon.com/ADAFRUIT-INDUSTRIES-2260-HDMI-BACKPACK/dp/B011P0ODN8/ref=sr_1_4?dchild=1&keywords=adafruit+hdmi+backpack&qid=1594409240&s=electronics&sr=1-4)

* Lastly, connect a [remote keyboard](https://www.amazon.com/gp/product/B01E3B81HU/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1).

### Step 3 - Download the Jetson Xavier NX Developer Kit SD Card Image [Downloadable-URL](https://developer.nvidia.com/jetson-nx-developer-kit-sd-card-image)

### Step 4 - Flash a micro SD Card using Etcher on your local host & follow documentation via the NVIDIA Getting Started page.

* Download Etcher [URL](https://www.balena.io/etcher/)
* Writing the SD Card Image [[NVIDIA - Getting Started With Jetson Xavier NX Developer Kit]](https://developer.nvidia.com/embedded/learn/get-started-jetson-xavier-nx-devkit#write)

### Step 5 - Power on device. 
* Plug in 19V AC power and connect the power to the board.
* Device will automatically boot and log itself in. 
* Configure appropriate settings for your use case (SSH, Docker, Kubernetes, etc.) 

### Step 6 - Setup [Nvidia-docker] [Nvidia docker wiki page](https://github.com/NVIDIA/nvidia-docker/wiki/NVIDIA-Container-Runtime-on-Jetson)

### Step 7 - Configure SSH with X11 Forwarding to display screen via SSH. See /etc/ssh/  [directory](https://github.com/mzibitsker/xavier-nx-dev/tree/master/etc/ssh) for config files

### Step 8 - DeepStream [Getting Started](https://developer.nvidia.com/deepstream-getting-started)
* Download debian file
* After download completes, install by: 
``$ cd Downloads `` 
``$ sudo dpkg -i deepstream-5.0_5.0.0-1_arm64.deb`` 
``$ sudo apt-get install -f`` 
* Additional Documentation [Developer Guide](https://docs.nvidia.com/metropolis/deepstream/dev-guide/index.html)

### Step 9 - Download [Python Sample Apps & Bindings](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps)
`$ sudo apt update`
`$ sudo apt install python3-gi python3-dev python3-gst-1.0 -y `

### Step 10 - Download TLT [Transfer Learning Toolkit Getting Started](https://developer.nvidia.com/tlt-getting-started)
*[Metropolis Documentation](https://docs.nvidia.com/metropolis/TLT/tlt-getting-started-guide/index.html)
* Pull command `docker pull nvcr.io/nvidia/tlt-streamanalytics:v2.0_dp_py2`

### Step 11 - Test Basic Gstreamer pipelines
* With USB webcam `gst-launch-1.0 v4l2src device=/dev/video0 ! xvimagesink`
* With RTSP Stream `gst-launch-1.0 rtspsrc location=<rtsp_url> latency=0 ! decodebin ! fpsdisplaysink text-overlay=true -v`

### Step 12 - Install Kubernetes [Data Center Documentation [Local GPU version]](https://docs.nvidia.com/datacenter/kubernetes/kubernetes-upstream/index.html)

### Step 13 - Install nginx to enable the configuration of a RTMP server [[nginx documentation]](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/?_ga=2.177820834.643695471.1594853926-465382293.1594853926#installing-nginx-dependencies)






