# Output Data Format

No matter which tool you use the GUI will download the transect data into a JSON file. If you're unfamiliar with this data structure, it is essentially a python [dictionary](https://www.geeksforgeeks.org/python-dictionary/) or a list in many other programming languages. It is a common file type that is supported by many software and programming languages, however an easy way to access it is using the python `json` library:

```
import json
f = open("_FILE_NAME_.json")
dat = json.load(f)
```

This will load the data into a dictionary which you can easily manipulate for your purposes.

## File Structure

* The <ins>single transect</ins> tool will output three fields:
    * `x`: The x coordinates of all points in the transect
    * `y`: The y coordinates of all points in the transect
    * `Cut`: The value of all points along the transect line
        * If the file is an image, this will be the mean RGB value of the pixel at that point
        * If the file is a NetCDF file, this will be the value of the chosen dataset at that coordinate

* The <ins>multi transect tool</ins> will output a field `Cut #` for each transect you draw
    * Each of these fields will hold the three output fields from the single transect tool

* The <ins>marker tool</ins> will be very similar with a `Cut #` field for each transect orthogonal to the drawn line in the order that they were created.
    * In addition, there are two fields `Click X` and `Click Y` that hold the coordinates for each point of the drawn line, and `Width` field which holds the width used for each transect.

* The <ins>multi marker tool</ins> will contain a `Marker #` field for each marker drawn which holds the data for each marker



