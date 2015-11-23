# Operation Instructions
## Please Note: 
When running the code its important to remember a couple of things. 
* The system is multi threaded, that means the more cores you have, the faster the code will run. Don't use more cores than your system has however. 
* Resizing and rotating images takes orders of magnitude longer than timestreaming the image. If you opt to also resize on the fly, be aware that this will slow down processing times significantly

## Arguments
* -l : The log destination
* -d : Debug mode on
* -c : The Location of the CSV
* -t : Number of threads to use (Default = 1)

### The command to run the code:

`    $ python exif2timestream.py -l log -d -c <Location of Config File>` -t <Number of threads>