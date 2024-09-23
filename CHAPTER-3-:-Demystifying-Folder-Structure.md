## Folder structure and Files Explained
The folder entitled R1 contains all the project files which are very necessary for quick demonstration of project we are implementing in our final year. Note that :- this is only 30% of actual project.

### Frames (Folder)
This folder houses all the frames which were generated as the output. The frames were generated via `Frames.py` python file. This files houses `get_frames(video)` which splits the video in frames, each of one second. All the resultant frames are stored in this Frames folder.

### 25-Sep.csv (Dataset)
An OBD Dataset. Taken for reference purpose if needed.

### Frames.py (Python File)
This is responsible for generation of frames and splitting them. For Example :- Our video is of length `01:13` then the frames we will get are `73`

### Pothole_Trial_25.mp4 (Input video)
This video serves an an input video recorded via OBD. 

### Traffic_monitoring.ipynb (First Notebook)
This is the **first** file to start the execution. In this notebook, we are monitoring the traffic by feeding the input video and classifying the objects in them as cars, person, truck and motorcycle. By determining ho much each of them are in frames we will give out our findings about traffic and write the data into csv file namely `firstop.csv` for further analysis.

### check_traffic.ipynb (Second Notebook)
This is the **second** file which should be executed after `Traffic_monitoring.ipynb`. Read the data, Apply necessary condition to derive findings related to classification and analysis.

### count_objects.py (Python File)
This file counts number of cars, person, motorcycle and truck in each frame. This might give us a number by which we determine whether the area is highly populated by vehicles or not.

### Firstop.csv (Resultant Dataset)
All our findings related to our video with respect to the OBD Dataset has been written onto this file.