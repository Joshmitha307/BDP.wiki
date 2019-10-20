### Name : Joshmitha Tammareddy

### Class Id : 25

### Mail : jtgc3@mail.umkc.edu

******************

### Topic : Spark Programming Transformations and Actions

******************

**1. Install Intellij Idea 2019.1.1**

**2. Install scala tools while installing Intellij Idea 2019.1**

**3. a) Create a project in scala and select SBT after that run a sample program**

   **b) Set the hadoop home directory to (Drive_Letter)://winutils in the program**

**Task 1 : Spark program on word count with two transformations and two actions.**

**In actions we used count, foreach, take.**

**take() - This function returns elements. Here it is used to return the output.**

**foreach() - It is used to store the output. It does not return any values.**
 
**We used transformations map, flatmap , reducebykey**

**flatmap() -  one to many transformation. Each word is treated as an individual element.**

**map() -  one to one transformation. it's function depends on the condition. Here, function is used to count the number of times a word is repeated.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/1.JPG?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/2.JPG?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/3.JPG?raw=true)

**Task 2 : Secondary Sorting**

**Secondary sorting is used to sort the values in the reducer phase.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/4.JPG?raw=true)

**Here we split the input by "," and used the map, after then we used groupbykey, mapvalues in the reducer phase.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/5.JPG?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/6.JPG?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/7%20(1).JPG?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP%201/Documentation/8.JPG?raw=true)
