**Welcome to the utfa wiki**

**UTF-8 analysis for files and web pages**

utfa.py is a Python script which analyses files or web pages into counts of all UTF-8 characters.  It can also (using -b byte mode) analyse the data into component bytes if a file or web page is not encoded using UTF-8.

I hope it will be useful for you.  Please let me know of any problems or suggestions for improving the script.  

John

**Release history**

2015-08-01 v1.0

**Description**

The utility is described with examples in the project help page `README.md`.  Additional description is provided in the PDF file `utfa.pdf`.

**Future possible modifications**
 
  * test on other platforms than OS X
  * option to omit rows from the lower 128 characters where no characters are in each 16 byte segment 
  * support for UTF-16 and UTF-32
  * word count and other text file analysis (e.g. part of speech)
 