### Name : Joshmitha Tammareddy

### Class Id : 27

### Mail : jtgc3@mail.umkc.edu

**************************

### Topic : Hadoop 

### Task : Wordcount

**************************


### Input : 

This is the sample.txt file which we are using as the input for the wordcount program.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/12i.JPG?raw=true)

Here a jar file is created in the cloudera input path, which is used foe the output.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/1e.JPG?raw=true)

The code contains two parts mapper and reducer. In the mapper part it takes the whole text file and splits them into each word or tokens. This is the input for the reducer part. It shows the output in key value pairs. The word is the key and the frequency of the word is the value. It reads each word if it is the word that has already occurred it increases the count if not a new key value pair is formed.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/1l.JPG?raw=true)

Again a new jar file is created for the second part of the part of the task .

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/2e%20(1).JPG?raw=true)

Here also the same procedure is followed as in the first path but the only difference is that instead of total wordcount we count only the words starting with a and frequency of each word starting with a.
Here it only reads the words starting  with a and increases its count based on the words repeated.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/2l.JPG?raw=true)

This is the operation happening from mapping to reducing

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/pe.JPG?raw=true)


1-13 numbers are given as the input for identifying prime numbers.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/pi.JPG?raw=true)


We start with i=0 and w an integer we see the modulus by 1 and if answer is 0 then it is a prime number.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/pl.JPG?raw=true)



**************************

### Output : 

1. This is the output for total frequency of words after visualizing in the hue.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/1o.JPG?raw=true)

2. This is the output for the frequency of words starting with the letter a.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/2o.JPG?raw=true)


3.This is the output for displaying prime numbers.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%202/Documentation/Screen%20Shot%202019-08-28%20at%2011.53.40%20PM.png?raw=true)