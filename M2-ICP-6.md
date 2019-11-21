### Name : Joshmitha Tammareddy

### Class Id : 25

### Mail : jtgc3@mail.umkc.edu

***************************

### Topic : GraphX and GraphFrames

*************************

**Part 1 :**

**1. Import the dataset**


**Import the dataset as a csv file and create data frames directly on import ,then create graph out of the data frame created**

**Input :**

**trips.csv and station.csv files are imported and data frames are created. A temporary view is created to store them as Trips and Stations.The station vertices and trips edges are renamed and total edges, vertices, stations are displayed.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/input.png?raw=true) 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/schema.png?raw=true)

**Edges output**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/edges%20output.png?raw=true)

**Vertices output**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/vertices%20output.png?raw=true)

**2. Triangle Count :**

**The trianglecount function computes the number of triangles passing through each vertex.**

**Input :**

**We find the triangle count in the station graph for all vertices and display them.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/triangle%20count.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/triangle%20count%20output.png?raw=true)

**3. Find Shortest Paths w.r.t. Landmarks**

**Input :**


**Two landmarks Japantown and Santa Clara County Civic Centre are selected and shortest paths are found.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/shortest.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/shortest%20output.png?raw=true)

**4. Apply Page Rank algorithm on the dataset**


**PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.**

**Input :** 


**The probability is reset from 0.15 to 0.01.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/page%20rank.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/page%20rank%20output.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/page%20rank%20output2.png?raw=true)

**5. Save graphs generated to a file**


**The graphs that are generated for both the vertices and the edges are to be stored in a separate vertices and edges folder. It is stored in Graphs2 folder.**

**Input:** 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/saving.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/saving%20output.png?raw=true)

************************


### Bonus : 

### Procedure : 

**1. Apply Label Propagation Algorithm**

**Input :** 

**Maximum 5 iterations are done and id, label columns are displayed.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/label%20propagation.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/Label%20Propagation%20output1.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/Label%20propagation%20output2.png?raw=true)

**2. Apply BFS algorithm**


**This algorithm finds the shortest path from one vertex to another vertex.**

**We perform BFS for those elements with id = Japantown to dock count value less than 15**

**Input :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/BFS.png?raw=true)

**Output :**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP6/Documentation/BFS%20output.png?raw=true)
