### Name : Joshmitha Tammareddy

### Class Id : 25

### Mail Id : jtgc3@mail.umkc.edu

*****************************

### Topic : Distributed Collection of Data using Graph Frames and GraphX

*****************************

### Procedure : 

**Add the dependencies requires in the build.sbt file.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/build.png?raw=true)
 

**1. Import the dataset**

Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/import.png?raw=true)

**2. Concatenate chunks into list & convert to DataFrame**

Here two columns named 'lat','lan' from the Stations data frame.

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/concat.png?raw=true)

**Output :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/concat%20output.png?raw=true)

**3. Remove duplicates**

The 'distinct' command is used to check for any duplicate values in the data frames.

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/distinct.png?raw=true)

**Output :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/distinct%20output.png?raw=true)

**4. Name Columns, Output data frames, Create vertices**

Here we rename the existing columns.

"name" a vertex in the station data set is replaced by "id"

"start station" and "end station" edges in the trip data set are replaced by "src" and "dst" respectively.

Vertices are created from both the data sets. 

The Output data frames are shown.

**Input  :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/1.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/2.png?raw=true)

**Output :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/few%20output.png?raw=true)

**5. Show some vertices**

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/show.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/vertices%20output.png?raw=true)

**6. Show some edges**

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/show.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/edges%20output.png?raw=true)

**7. Vertex in-Degree**

**Input :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/indegrees.png?raw=true)

**Output :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/indegree%20output.png?raw=true)

**8. Vertex out-Degree**

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/outdegrees.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/outdegree%20output.png?raw=true)

**9. Apply the motif findings**


The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.

**Input :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/motifs.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/motifs%20output.png?raw=true)

****************************

### Bonus : 

**1. Vertex degree**

**Input** :

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/vertex%20degree.png?raw=true)

**Output :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/vertex%20degree%20output.png?raw=true)

**2. What are the most common destinations in the dataset from location to location**


This is  done using the groupby function and set the limit to 10 inorder to display the top 10 common destinations.

**Input :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/common%20dest.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/common%20dest%20output.png?raw=true)


**3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.**

It is implemented using the join operation.

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/high%20few.png?raw=true)

**Output :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/high%20%20few%20output.png?raw=true)

**4. Save graphs generated to a file**

The graphs that are generated for both the vertices and the edges are stored in a separate vertices and edges folder called Graphs1.

**Input :** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/save.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP5/Documentation/save%20output.png?raw=true)
