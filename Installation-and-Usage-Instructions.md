# How to install, and Operate Exif2Timestream

This Document provides instructions on how to install Exif2Timestream to an ubuntu machine, and also outlines the usage of the Program. 
Please note, for all csv input variable explinations, please read [CSV Parameters](https://github.com/borevitzlab/exif2timestream/wiki/CSV-Parameters)

## Installation Instructions

### Setup Virtual Python Environment
First Step is to make sure you have virtualenv installed. This can be done with:

`    $ pip install virtualenv`

Next step is to create a directory for you to work inside. In this case, we will call it exif. We also need to move inside this directory at the same time. 

`    $ mkdir exif`

`    $ cd exif`

Now we will create the Virtual environment

`    $ virtualenv venv`

At this point we have created our python virtual environment. Any time we wish to use this virtual environment we must run the command:

`    $ source venv/bin/activate`

Any time we want to stop using this virtual environment we must run the command (but we don't need to run this now):

`    $ deactivate`

### Clone Git Repository and checkout Branch
The first step is to clone the repository where the exif2timestream code resides, and enter the directory

`    $ git clone https://github.com/borevitzlab/exif2timestream.git`

`    $ cd exif2timestream   `

Next step is to checkout the latest branch at this point. eventually this will be pulled back into the develop branch. 

`    $ git checkout directory_changes_and_csv`
### Install Dependencies
I'm not sure why, but the install script will not install numpy, scikit-image, and scipy properly. Therefore, you need to install these separately. 

`    $ pip install numpy`
`    $ pip install scipy`
`    $ pip install scikit-image`

This will install all required python packages for the system.

`    $ ./install`
### Establish CSV File
For all information related to the CSV required, please see [CSV Parameters](https://github.com/borevitzlab/exif2timestream/wiki/CSV-Parameters)
## Usage of program
When running the code its important to remember a couple of things. 
* The system is multi threaded, that means the more cores you have, the faster the code will run. 
* Resizing images takes orders of magnitude longer than timestreaming the image. 

### The magic command to run the code:

`    $ python -m exif2timestream -l log -d -c <Location of Config File>`