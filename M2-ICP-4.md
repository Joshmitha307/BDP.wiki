### Name : Joshmitha Tammareddy


### Class Id : 25


### Mail : jtgc3@mail.umkc.edu

*******************

### Task : Apache Spark Streaming

******************

### Task 1 :  Spark Streaming using Log File Generator

**Spark streaming is used for real time transmission of data.**

**Using file.py we are generating log files. Here we are generating 30 log files for the lorem.txt to be saved.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/file.png?raw=true)

**For the wordcount of these log files we are using the streaming.py . We set the Spark and Hadoop environment paths and each log file is passed and wordcount is done.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/streaming.png?raw=true)


**First execute streaming.py and then file.py**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/fileoutput.PNG?raw=true)

****************

### Task 2 : Spark Streaming for TCP Socket: 

 ### For wordcount using Tcp socket we give the port address. Then start it in the command prompt using netcat and then execute wordcount.py. 

 ### We can give any data in the command prompt whose output i.e wordcount is returnedwhile executing wordcount.py. It also shows at which time text is entered and then the wordcount. 

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/wordcount.png?raw=true)

**Output**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/wordcountoutput.PNG?raw=true)


**Here we create a socket manager and the internet address of IPV4 for the TCP connection and stream the data. It listens to the port and accepts the data and streams it successfully. If any error occurs the client is disconnected.**


![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/socketlisten.png?raw=true)

**Here we create a DStream that connects to the port. Each line of lorem.txt is split into words. The wordcount is done batch wise.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/Fullwordcount.png?raw=true)

**First execute socketlisten.py and then fullwordcount.py**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/socketlistenoutput.PNG?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/fullwordcountoutput.PNG?raw=true)

*****************

### Bonus : Spark Streaming for Character Frequency using TCP Socket

**A local streaming context with two working thread and batch thread with interval of 1 sec is created and also a DStream that connects to the hostname is also created. Each line is split into words and the wordcount is done batch wise. The elements are printed in the console.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/charfreq.png?raw=true)

**Start the netcat in command prompt and then execute charfreq.py. Give the text in command prompt. Its frequency is shown in pycharm terminal.**

![](https://github.com/Joshmitha307/BDP/blob/master/M2%20ICP4/Documentation/charfreqoutput.PNG?raw=true)
