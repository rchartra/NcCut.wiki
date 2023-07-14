# Installation Instructions

## Linux and Mac

1. Clone repo in desired directory
2. From terminal at directory:

```
python3 -m venv venv\
source venv/bin/activate\
pip install -r support\requirements.txt\
python3 cutview.py
```

3. Ensure any images/NetCDF files you'd like to view are in the repo directory
4. To exit virtual environment when finished:
 
```
deactivate
```

5. After initial installation to run program use:

```
source venv/bin/activate
python3 cutview.py
```

## Windows

1. Clone repo in desired directory
2. From cmd at directory:

```
python -m venv venv
venv\Scripts\activate
pip install -r support\requirements.txt
python3 cutview.py
```

3. Ensure any images/NetCDF files you'd like to view are in the repo directory
4. To exit virtual environment when finished: 

```
deactivate
```

5. After initial installation to run program use:

```
venv/Scripts/activate
python3 cutview.py
```

# Common pitfalls

* You will need to have [python](https://www.python.org/downloads/) installed on your computer
* Ensure you have X11 on your computer (not always the case on Macs)

## Windows specific:

* You might need to write the full path to the python executable on your computer
  * can be found by: where.exe python
* If you installed the python launcher when you installed python you can do

```
py -m venv venv
```

## Support

* Stuck? Reach out to rchartra@uw.edu