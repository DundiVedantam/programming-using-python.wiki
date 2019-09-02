# json2xml converter

Simple Python Library to convert JSON to XML


## # Features

It lets you convert json to xml in following ways:

* from a json string
* from a json file
* from an API that emits json data

# Converting python as binary
1. cython -2 --embed -o json2xml.c json2xml.py
2. gcc -v -Os -I  /usr/include/python2.7 -lpython2.7 json2xml.c -o json2xml

#cython -2 --embed -o nc_json2xml.c nc_json2xml.py
#gcc -v -Os -I  /usr/include/python2.7 -lpython2.7 nc_json2xml.c -o nc_json2xml
