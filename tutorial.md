CSV Reading and Writing
=============================
####Also: How to convert between CSV and XLS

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
1. This is done the same whether in Django or not.
2. In this example the the data from the file is being stored in a list, but you could put anything you wish there.  The rows are automatically returned as a list of strings.
3. The 'rb' is required to let it know you are reading a csv

#####Writing a CSV:
```
import csv
from django.http import HttpResponse

def csv_view(request)
  response = HttpResponse(content_type='text/csv')
  response['Content-Disposition'] = 'attachment; filename="filename.csv"'
  writer = csv.writer(response)
  writer.writerow(['First row', 'A', 'B', 'C'])
  writer.writerow(['Second row', 'D', 'E', 'F'])
  return response
```

1. The response is given the type 'text/csv' so that the browser does not confuse it with an HTML file.
2. The 'Content-Disposition' contains the filename for the CSV
3. csv.writer expects a file object, in this case we are using the HTTPResponse.
  3.1 Python allows for you to open a file and write to it using the same code as the reading example above, replacing the 'rb' with 'wb', but this is not recommended for use in Django.
4. each row needs to be passed the the writer individually (for lots of data, just use a loop).  The writer.writerow method can take in a list or a tuple.

#####Converting a CSV to and XLS:
```
import csv
import xlwt

wb = xlwt.Workbook()
ws = wb.add_sheet('data')
  with open(csv_filename, 'rb') as csv_file:
    reader = csv.reader(csv_file)
    for r, row in enumerate(reader):
      for c, val in enumerate(row):
        ws.write(r, c, val)
return wb
```

1.  Take in the file name for the csv, open it up and read it in
2.  Place the data into the worksheet (in this case there is only one) and then return the finished workbook.