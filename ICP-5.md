### Name : Joshmitha Tammareddy

### Class id : 25

### Mail : jtgc3@mail.umkc.edu

**************

### Topic : Sqoop

**************

### Task : Using Sqoop to import and export tables.

***************

### Task 1 : Import and export mySQL tables to HDFS

**First the mySQL service has to be started.**


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1a.png?raw=true)

**List all the databases and create a database of your own and use that.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1b.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1c.png?raw=true)

**Create a table and insert the records in it.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1d.png?raw=true)

**Now import the table to hadoop using sqoop**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1e.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1f.png?raw=true)

**Import the table to the directory which you have created.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1g.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1h.png?raw=true)

**Using the cat command verify the imported directory.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1i.png?raw=true)

**An employee table is created in mysql in order to import it from hadoop to mysql.**


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1j.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1k.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1l.png?raw=true)

**After exporting it you can see it in mysql.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/1m.png?raw=true)

***********************


### Task 2 : Exporting files from hive to mysql

Here the main task is to create a table in hive and export it to mysql. Stocks table is exported.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-21%20at%205.39.41%20PM.png?raw=true)


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-21%20at%205.42.13%20PM.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Screen%20Shot%202019-09-21%20at%205.42.25%20PM.png?raw=true)


*****************

### Task 3 : Performing queries on a database.

**Using the stocks data and a table is created in hive and data is loaded into it.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3a.png?raw=true)

**Create a table in mysql so that we can export the hive table to mysql using sqoop.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3d.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3e.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3c.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3f.png?raw=true)


### Computing statistics

**It shows the time taken to analyze the data by performing mapreduce tasks**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3g.png?raw=true)

### Wordcount

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3h.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3i.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3j.png?raw=true)

### Identifying patterns

**a. Top 10 values for ibm stocks**

**Displaying the date which is ordered by value5 in the descending order**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3k.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3l.png?raw=true)


**b. To identify the stocks where the difference between open and close prices is less than 2.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3m.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3n.png?raw=true)

**c. To identify stock with the maximum volume(val5) and show it's adjusted closing price(val6), closing price(val4).**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3o.png?raw=true)

**d. Using regular expression to identify a given input.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/3p.png?raw=true)

********************

### Bonus : 

**Saving queries results into a hive table.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Bonus1.png?raw=true)


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Bonus2.png?raw=true)

**Check the table wordcount using the query select * from wordcount.**

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Bonus3.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%205/Documentation/Bonus4.png?raw=true)
