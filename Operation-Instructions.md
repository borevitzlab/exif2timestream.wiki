
# Using the Program
When running the code its important to remember a couple of things. 
* The system is multi threaded, that means the more cores you have, the faster the code will run. 
* Resizing images takes orders of magnitude longer than timestreaming the image. If you opt to also resize on the fly, be aware that this will slow down processing times significantly

### The command to run the code:

`    $ python exif2timestream.py -l log -d -c <Location of Config File>`