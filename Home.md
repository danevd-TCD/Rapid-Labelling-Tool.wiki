# Welcome to the Rapid-Labelling-Tool wiki!
![](https://github.com/danevd-TCD/Rapid-Labelling-Tool/raw/master/images/MLC-4.png)

This project represents the culmination of three months' work in fulfilment of my final-year thesis project in Engineering with Management,in Trinity College Dublin, Ireland.

A brief synopsis of the project background, and how my developed prototype tool aims to help:

Machine learning requires annotated, pre-processed datasets. In the case of computer vision, we require vast amounts of images to serve as inputs for our learning algorithm. These images must be sufficiently categorised such that an algorithm can gather meaningful information out of each, and categorise future input images accurately. 

The process of categorising and annotation these input images is laborious and tedious. In response, I have created a python-based visual interface that streamlines the process. A user can load input image data, define their annotations and categories, and proceed through each image annotating as they go. Finally, output is saved in .json and/or .xlsx format.

Known limitations of the software as it stands (2020-04-09):

* Currently only accepts input in .jpg format. Meant to add support for .png and other formats that PILLOW can convert, but ran out of time and was afraid to touch the file import code section so close to the deadline.

* No user sessions in the image navigation: when a user navigates forwards/backwards through images, their work is not saved if they decide to revisit a particular image later on. That is to say: when a user selects the annotations for an image, those annotations are written to a file; however, if the user navigates away, and then back to this same image, their previously-entered values are **not** remembered and updated back as they were. This is not an impossible feature, but was simply infeasible due to project time constraints

* Edge cases exist where a user may accidentally block file access to the output folder if they have already navigated to it. I believe the answer to this is a try/except clause, but this issue surfaced late in development and I consider it enough of an edge case as to be unlikely to occur in real use.

* Not sure how to select a bounding-box colour in the OLC window that's sufficiently visible against any background. 