Welcome to the Spark Streaming and ML Algorithms wiki!

Links : https://youtu.be/8tPUolm89YY

Report for the lab [worddoc](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/lab%204%20doc.docx)

Team : 6

Chandrasekhar Pentakota (class ID : 9)

Mustafa Bilal (class ID : 15)

# Task 2 

### Objective :  

Use the Classification Algorithms Naïve Bayes, Decision Tree and Random Forest for the same attribute classification.

Feautures :  Comparison of all the three classification algorithms and finding out the best one with the same attributes.

### Steps : 
Input –

![input](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/inp.png)
  

### Naïve Bayes Model Output –
 
![input](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/navo.png)


### Decision Tree Model Output –

![input](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/dto.png)

 
### Random Forest Model Output –

![input](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/rfo.png) 



All the above three models used four features out of all which contributes for the well most prediction. The feautures include reason for absence, body mass index, age and transportation expense. The last one is included because people may think about their transportation expenses if they are not willing to go work on that day. Random forest model works best out of all the three models which got the highest accuracy for the model. The Confusion matrix, Accuracy based on FMeasure, Precision & Recall for all the algorithms is calculated and can be found from the output images.

## Code 👍 

### Naïve Bayes Model

![navb](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/navb.png)

![navb](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/navb1.png)
 
### Decision Tree Model

![navb](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/dt.png)

 
### Random Forest Model

![navb](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/rf.png)

 
# Task 3 

### Objective 👍   

Perform Word Count on Twitter Streaming Data using Spark.

### Feautures :  

This program takes streams of data from the twitter and the other program does word count on the collected streaming data.

### Steps : 

Input –

The below data is live streaming data which is generated with the help of python code.

![tso](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/tso.png)

Output –

![tso](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/tswo.png)

 

### Code :

The below code is to get twitter streaming data using tweepy library in python using some unused port number on the system.  

![tso](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/ts.png)


The below code is to run word count on the collected streaming data using map and reducebykey actions from the spark rdd.

![tso](https://github.com/chanduhub/BigDataProgramming/blob/master/Lab4/documentation/tsw.png)


 

