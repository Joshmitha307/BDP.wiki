### Name : Joshmitha Tammareddy

### Class Id : 25

### Mail : jtgc3@mail.umkc.edu

**************************

### Topic : Dataframe and SQL
  
***************************

### Task 1 : 

### Import the dataset and create data frames directly on import.

**We enter  the Spark session and import the required functions.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/code.png?raw=true)


### Save data to file

**We create a dataframe and data is loaded into it. We  do this by using Spark SQL and we convert the RDDs to dataframes.**
 
**We save the path and data is loaded into dataframes using the path.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/save.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/output1.png?raw=true)

### Check for Duplicate records in the dataset.


**We check for any duplicate records present in the dataset by specifying the below fields and if their count is greater than 1.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/duplicate1.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/duplicate2.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/duplicate%20output.png?raw=true)

### Apply Union operation on the dataset and order the output by CountryName alphabetically. 

**We apply union operation and combine both the dataframes. We also print them in alphabetical order using order by.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/union.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/union%20output1.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/union%20output2.png?raw=true)

### Use Groupby Query based on treatment.

**By using the treatment field we group the elements in the dataframes and display them.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/groupby.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/groupby%20output.png?raw=true)

*************************

### Task 2 : 

### Apply the basic queries related to Joins and aggregate functions (at least least 2)

**The data is split into 2 dataframes and joined using join operation and by using temp view as left and right using SQL**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/join.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/join%20output.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/join%20output2.png?raw=true)

### Maximum and Average Age:

**We select and display the aggregate maximum and average age from the dataset.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/max%20and%20avg.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/max%20age%20output.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/Avg%20age%20output.png?raw=true)

### Write a query to fetch 13th Row in the dataset. 

**We display all the elements in the 13th row in the dataset.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/13th.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/13th%20output.png?raw=true)

**********************

### Bonus : 

### Write a parseLine method to split the comma-delimited row and create a Data frame.

**We split the fields using timestamp, age and no emply and display all the three fields together.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/parse%20line.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP3/Documentation/parse%20line%20output.png?raw=true)


