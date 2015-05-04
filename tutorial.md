csv reading and writing in django (bonus: converting between csv and xls)

CSV's are extremley useful, can give lots of data, come from lots of places (MySQL database, Google Forms, ect.)
Need to be able to take this data in to django
after doing stuff with it, want to create a new csv and spit the data back out for storage
bonus: convert the final csv to xls for pretty viewing in excel

##CSV Reading and Writing
###Also: How to convert between CSV and XLS

A CSV (Comma Seperated Values) is extremley useful as it is a common format for importing and exporting data.  They can be used with MySQL databases, Google Forms, and can be edited and viewed in Excel.  Python has a `csv` module that implements all the classes needed to interact with these files, namely the `reader` and `writer` objects.

#####Reading a CSV:
```
import csv
def read_file(file_name):
  thelist = []
  with open(file_name, 'rb') as csvfile:
    thereader = csv.reader(csv.reader(csvfile, delimiter=',', quotechar='"')
    for row in thereader:
      thelist.append(row)
```

#####Writing a CSV:
```
import csv

```