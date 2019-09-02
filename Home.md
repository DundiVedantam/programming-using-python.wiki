# json2xml converter

Simple Python Library to convert JSON to XML

## [json2xml_In_Folder.py](https://github.com/DundiVedantam/programming-using-python/blob/master/json2xml_In_Folder.py)
   Converting all JSON files to XML files in a folder 

## [json2xml.py](https://github.com/DundiVedantam/programming-using-python/blob/master/json2xml.py)
   Will convert particular file****
   it takes json file as argument 
   ex:
        json2xml.py test.json 
        convert test.json to test.xml     

## # Features

It lets you convert json to xml in following ways:

* from a json string
* from a json file
* from an API that emits json data


# Converting python as binary
1. cython -2 --embed -o json2xml.c json2xml.py
2. gcc -v -Os -I  /usr/include/python2.7 -lpython2.7 json2xml.c -o json2xml
