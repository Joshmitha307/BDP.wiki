### Name : Joshmitha Tammareddy

### Class id : 25

### Mail id : jtgc3@mail.umkc.edu

*************

### Topic : Parallel Indexing in Solr and Lucene

*************

### Task : Executing queries on books and films dataset.

*************

First we have to check whether solr is there or not by giving solrctl command.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/1.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/2.png?raw=true)

### Films dataset : 

A new collection is created and listed . Later the films dataset is created in the directory.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films1.png?raw=true

We edit the schema.xml file according to the dataset.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films3.png?raw=true)

The configs are uploaded from films to cloudera.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films4.png?raw=true)

Now open the Solr in the cloudera browser. There we can find the films dataset. In the Documents section we have to upload the data to films from the downloaded films.csv file. Copy the data from films.csv and paste it in the document section and select the file type as csv. If we get the status as success the data is uploaded successfully and we can see the number of documents.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films5.png?raw=true)

This is the total dataset of the films.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films6.png?raw=true)

### Query 1 : 

We are displaying the name of the films with genre as Thriller. 


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films7.png?raw=true)

### Query 2 : 

We are displaying the movies releases from 2004/07/04 and so on. The fields displayed are name and the director of the film. 


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films8.png?raw=true)

### Query 3 : 

Here we are displaying the films directed by David in the genre Thriller and displaying the name and release date fields.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films9.png?raw=true)

### Query 4 : 

We display the films name with Harry and released from 2002 to 2004 and the fields displayed are name, author and genre.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films10.png?raw=true)

### Query 5 : 

We display all the movies which have Harry in their title along with director and genre.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/films11.png?raw=true)

***********

### Books dataset : 

In the new collection upload the books dataset by copying the data and pasting it.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books1.png?raw=true)

### Query 1 : 

We are displaying the books written by Isaac Asimov in the json format.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books2.png?raw=true)

### Query 2 : 

Here we are display the books by George R.R Martin and only those instock in json format.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books3.png?raw=true)

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books4.png?raw=true)

### Query 3 : 

Here we are displaying the books only instock with their price in ascending order. The name and price fields are displayed in csv format.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books5.png?raw=true)

### Query 4 : 

Here we are displaying the books with sequence 2 to * with their price in ascending order. The name and price fields are displayedin csv format.

![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books6.png?raw=true)

### Query 5 : 

Here we are displaying the books which are not instock with their price in ascending order. The name, author and version fields are displayed in csv format.


![](https://github.com/Joshmitha307/BDP/blob/master/ICP%206/Documentation/books7.png?raw=true)



