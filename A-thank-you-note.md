The author would now like to list, with great thanks to their respective authors, the Python packages used in making the development of this rapid labelling tool possible.

## PySimpleGUI
[PySimpleGUI](https://pysimplegui.readthedocs.io/en/latest/) is undeniably the single most powerful and important package used in the creation of the rapid labelling prototype tool. It is a complete graphical user interface framework for Python, designed to simplify GUI creation in the same way Python simplifies computer programming. The author wishes to state clearly: without PySimpleGUI, this project would not have been feasible to complete within the time limits imposed. As such, the author(s) of and contributors to the PySimpleGUI project deserve due recognition for enabling this work.

## Pillow
A fork of the now-depreciated Python Imaging Library (PIL), [Pillow](https://pillow.readthedocs.io/en/stable/) is a comprehensive visual data manipulation toolkit, capable of converting, scaling, cropping and merging images, amongst many other image processing capabilities. This project made extensive use of the image resizing functionality of Pillow, to reduce or enlarge input images as necessary for a consistent user experience.

## OpenPyXL
[OpenPyXL](https://openpyxl.readthedocs.io/en/stable/) is an open-source Python package that enables creation and manipulation of spreadsheet documents, with a focus towards the open .xlsx spreadsheet file format. In order to facilitate varying user needs, the finalised rapid labelling tool can output preprocessed visual data definitions in either (or both) a spreadsheet format or JavaScript Object Notation (JSON) file format. OpenPyXL enables both of these functionalities.

## Excel2json-3
[Excel2json-3](https://pypi.org/project/excel2json-3/) is a small but powerful package allows for the conversion of .xlsx document formats to a machine-readable JSON fileformat. When OpenPyXL creates a .xslx file, Excel2json-3 then converts it to a .json format. These two packages work in harmony to maximise functionality for users.