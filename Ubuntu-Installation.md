# Ubuntu Installation
This Document provides instructions on how to install Exif2Timestream to an ubuntu machine, and also outlines the usage of the Program. 

_Please note, for all csv input variable explinations, please read [CSV Parameters](https://github.com/borevitzlab/exif2timestream/wiki/CSV-Parameters)_

## Install Git
You will need to install git, in order to download the exif2timestream package. 
Open a terminal and type: 
`sudo apt-get install -y git`

## Clone the repository
Open a terminal and navigate to the directory where you want the exif2timestream package. 
` git clone https://github.com/borevitzlab/exif2timestream.git`

## Switch Branch
Open a terminal and navigate inside the exif2timestream directory. Run the command:
` git checkout develop`

## Setup Virtual Python Environment (Optional)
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

## Install Requirements

### Install System packages
Some computers may not have the required system packages required for Exif2timestream.py.. These include python, ect. A script has been created for just this purpose. Yu can run it by running the command 

` $ sudo ./extra_install.sh`

### Install Dependencies
This will install all required python packages for the system.

`    $ sudo ./install`

### Establish CSV File
If you need to create a CSV file from scratch, one with the most up-to-date headers can be found in the directory:
`   exif2timestream/test/config.csv `
_For all information related to the CSV required, please see [CSV Parameters](https://github.com/borevitzlab/exif2timestream/wiki/CSV-Parameters)_

### Test Installation
To test the installation, simply navigate to the root directory, and run python exif2timestream.py. 