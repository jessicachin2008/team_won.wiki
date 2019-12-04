# Technical Report

## Project Code Name: 			

Project WON 

## Project Title: 				

The Sleep Effect

## Team Member names: 		

Jessica Chin, Samuel Kim, and Abdirihman Mohamud

## Affiliation: Info-201:  		

Technical Foundations of Informatics
The Information School
University of Washington 
Autumn 2019

## Introduction

1. **Problem Situation**: 
Sleep can have many effects on the human body depending on how many hours a person sleeps per day. How does sleep deprivation impact people’s lives? We believe that there can be numerous positive and negatives effects associated with sleep and would like to discover how to navigate around these problems. In particular, we would like to gather evidence that would be beneficial for college students, that could help these students better manage their sleep schedule. The direct stakeholders would include everybody (emphasis on college students) while indirect stakeholders are the people you interact with on a day-to-day basis. Values are health, relationships, performance, driving, memory, mental health, and cognition. However, tensions might revolve around how much social time one can have, time for homework, time for entertainment, or even time for self-care. When it comes to gathering knowledge on sleep behaviours, some participants may feel the data being gathered is too personal to the participant’s lives. When we conducted our polls and gathered data, all the information used is anonymous and there is no way to tell who participated in the polls/datasets. Most of the data that was published at the time looked at the relationship between hours of sleep and GPA while considering other variables such as gender, age, depression, anxiety, and other mental health related issues. We would like to inform college students who may not get enough sleep every night how sleep can affect academic performance, mental health, and many other drawbacks. We are motivated to help spread the effects sleep can have on people’s lives and understand how to make the necessary changes to better their sleep’s habits. 

2. **What is the problem**: 
What possible indicators can affect people’s sleep schedule? Studies show that each and every person’s sleep habits can be generalized. It is recommended for college students to have between 7 to 9 hours of sleep. There are many downsides to not getting enough sleep, like memory issues, causing weight gain, messing with our mood, and impacting our health. 

3. **Why does it matter**: 
Lack of sleep usually correlates with decreased physical performance . All of these factors affect individuals on an everyday basis. Also, having too much sleep can be detrimental for health. Learning about possible consequences due to the lack of sleep can help us take positive steps towards a healthier life-style by increasing (or decreasing) the amount of sleep we get.

4. **How will we address the problem**: 
Since the problem involves the person making the decision to alter his sleeping pattern, we can’t force anyone to change their sleeping habits. However, we can give a good advice for the benefits of having the right amount of sleep. Each person is different, so the amount of sleep that a person needs can vary. We will consider other factors as well including individual scheduling, classes and more. 

## Research Questions

1. Does sleep have an adverse effect on GPA, mental health, and social well-being?

2. How does the action one does before going to bed affect people’s sleep patterns?

## The Data Set(s)

**Title**: “Sleep Study”

**Description**: This dataset was also found on StatCrunch and created by user shlee, last edited on November 14th, 2016. In their description of the dataset, the user is an instructor at Viterbo University who surveyed a sample of students who completed a skills test to measure cognitive function, answered questions about attitudes and habits, and kept a sleep diary to record time and quality of sleep over a two week period. This dataset surveyed 253 participants and includes 27 attributes. 
https://www.statcrunch.com/app/index.php?dataid=2007549

**Strengths and Weaknesses**: The strengths of this dataset include the extensive list of variables and observations, creating a system of numbers to track depression, anxiety, and stress, and keeping track of other useful information such as sleep patterns and GPA. The weakness of this dataset is how the author deems what is seen as moderate, high, and severe depression/anxiety/stress. We do not know how the author deemed what is acceptable for high depression/anxiety/stress and this coded assessment is based solely on a numbered variable the author has manufactured. Also, how does the author differentiate between levels of happiness? 

## Information Visualization

1. For the first visualizations, we would like to create a trend line. For the x-axis, we will provide a text input that allows the user to choose between depression score, anxiety score, stress score, number of drinks, and average sleep. On the y-axis, we will have a text input that includes the same variables as the x-axis. The user will be allowed to look at the relationships between the variables and see how they correlate with one another.

2. For the second visualization, we will create an interactive bar slider that shows the benefits and drawbacks for having a certain amount of sleep. We would have multiple sections with the scale being hours of sleep. For example, if the user scrolls to 8 hours of sleep, it would show a resulting image displaying sleep deprivation status. This visualization will be using data that has been already collected and processed. The information is shown in a histogram.

3. For the third visualization, we will have text input that take in values and will show a histogram of a calculated happiness score. The user will be able to input their amount of hours slept, their depression level, anxiety level, stress level, and number of drinks. These various input will allow the user to click the stimulate button and view their line of regression. We created this function to allow the user to see how they are affected by their various scores and apply this to their own lives. 

## Technical Description of Shiny Application

In the process of creating our shiny app, we created a UI and Server R files. We ran our ggplot code through our server file and presented the plot through our UI file. The data being run through our code was ran as a csv file. The libraries we used in our analysis library(shiny),
library(dplyr), library(tidyverse), and library(ggplot2). We organized the data with two folders holding our csv file and the other holding our picture files. The rest of our data is listed as code files. Our third information visualization answers the question, how does their sleep habits affect their sleep? We decided to look at how happiness can be evaluated based on depression, anxiety, and stress. We used a calculation based on hours of sleep, number of drinks, anxiety/depression/stress scores and created a happiness score based on these factors. To create a graph for happiness score, we used ObjReact to allow us to create a specific happiness graph based on the answers given.

## Conclusion

The strengths of our project is allowing other college students to understand the value of sleep and how sleep habits can affect mental health. The weaknesses of our project is that we are pulling evidence from one specific dataset and generalizing conclusions based on the dataset. This can limit our results, since we are not pulling from other data sources in our information visualization. In the process of doing this project, we learned that data pertaining to sleep can vary from variables used, participants, and reason for study. We learned that not all data is made the same way and can differ in size and representation. Sleep is a very wide topic and can be furthered research in a magnitude of different ways. In the future, we would like to research this topic through research projects, medical institutes, or on our own. Sleep is a basic human function and will continue to be researched until the end of time. 

## References

1. Lee, S. (2016). Sleep Study. Retrieved from https://www.statcrunch.com/app/index.php?dataid=2007549
2. Instructor for Pearson. (2011). Responses to Sleep Survey. Retrieved from https://www.statcrunch.com/app/index.php?dataid=501409
3. Fairview High School Instructor. (2018). Happiness vs Sleep/Exercise. Retrieved from https://www.statcrunch.com/app/index.php?dataid=2783940
4. Corp, R. (2016). Cell Phone OLI. Retrieved from https://www.statcrunch.com/app/index.php?dataid=1818094
5. San Diego City College Professor. (2017). Does Sleep Affects the Students GPA. Retrieved from https://www.statcrunch.com/app/index.php?dataid=2456344
6. Boucher, K. (2017).  Gender, Age, Year in College, Hours of Sleep, and GPA. Retrieved from https://www.statcrunch.com/app/index.php?dataid=2213550
7. Best, Mary (2019). Open Your Eyes About Too Little Shut-Eye. Retrieved from https://bettersleep.org/research/lack-of-sleep-a-public-health-epidemic/
8. National Sleep Foundation (2019). Why An All-Nighter Can Be Harmful To Your Health. Retrieved from https://www.sleepfoundation.org/articles/why-all-nighter-can-be-harmful-your-health


## Appendix 1: Data Dictionary


**Variable Name**,
Description,
Data Type,
Measurement Type

**Gender**,
1 = male, 0 = female,
Boolean,
Nominal

**ClassYear**,
1 = first year,
2 = second year,
3 = third year,
4 = senior,
Integer,
Ordinal

**LarkOwl**,
Early riser or night owl? Lark, Neither, or Owl,
String,
Nominal

**NumEarlyClass**,
Number of classes per week before 9 am,
Integer,
Ratio

**EarlyClass**,
Indicator for any early classes. 
0 = No early class,
1 = Has early class,
Boolean,
Nominal

**GPA**,
Grade point average (0 - 4 scale),
Double,
Ratio

**ClassesMissed**,
Number of classes missed in a semester,
Integer,
Ratio

**CognitionZscore**,
Z-score on a test of cognitive skills,
Double,
Ratio

**PoorSleepQuality**,
Measure of sleep quality (higher values are poorer sleep), 
Integer,
Interval

**DepressionScore**,
Measure of degree of depression, 
Integer,
Interval

**AnxietyScore**,
Measure of amount of anxiety, 
Integer,
Interval

**StressScore**,
Measure of amount of stress, 
Integer,
Interval

**DepressionStatus**,
Coded depression score: normal (0-9), moderate (10-20), or severe (21-35),
String,
Ordinal

**AnxietyStatus**,
Coded anxiety score: normal (0-7), moderate (8-14), or severe (15-26),
String,
Ordinal

**Stress**,
Coded stress score: normal (0-14) or high (15-37),
String,
Ordinal

**DASScore**,
Combined score for depression, anxiety and stress,
Integer,
Ordinal

**Happiness**,
Measure of degree of happiness (Number),
Integer,
Ordinal

**AlcoholUse**,
Self-reported: Abstain, Light, Moderate, or Heavy,
String,
Ordinal

**Drinks**,
Number of alcoholic drinks per week,
Integer,
Ordinal

**WeekdayBed**,
Average weekday bedtime (24.0 = midnight),
Double,
Ratio

**WeekdayRise**,
Average weekday rise time (8.0 = 8am),
Double,
Ratio

**WeekdaySleep**,
Average hours of sleep on weekdays,
Double,
Ratio

**WeekendBed**,
Average weekend bedtime (24.0 = midnight), 
Double,
Ratio

**WeekendRise**,
Average weekend rise time (8.0 = 8am), 
Double,
Ratio

**WeekendSleep**,
Average hours of sleep on weekend days, 
Double,
Ratio

**AverageSleep**,
Average hours of sleep for all days, 
Double,
Ratio

**AllNighter**,
Had an all-nighter this semester? 1 = yes, 0 = no,
Boolean,
Nominal


## Appendix 2: Reflections

**Jessica’s Reflection**: This project so far has been a rollercoaster for me. Initially, I was stuck at a roadblock not really understanding how Shiny works. To give me a boost, I thought starting to work on the assignment would help, but it only pushed me back. So the next time I do a project like this, I would start by watching the video tutorials given in our textbook. I learned a lot about how to problem solve. Due to the fact that there was not a lot of backbone and rules to follow, it was hard to find and solve issues and bugs, but cooperating and communicating with my teammates helped me a lot. The project positions me to be more understanding of the powers of R and the hundreds of packages you can install to make a program work. This project has helped me with ideating, communicating ideas across teammates, and put forth these ideas into code.

**Samuel’s Reflection**: This project was the first time that I worked with very big data set and analyzed it to create a resource for people to use. This was interesting because I’ve seen many different data science projects but I never had the drive to pursue a project like this. However, after starting this project, I was pleased to see how through data analysis, we are able to find out about different aspects of data that we might have not seen initially. From the time we started this project to up to this point, I was satisfied with the questions we were able to analyze and we were able to find the data to support those questions. The frustrating part of this project was the roadblock of not being proficient at R. Many times, I would run into bugs and it got a little annoying. In the future, the thing I would differently is to use an api to create a project since it would be another skill that I could use in the future. This project allowed me to both plan, create code, and analyze data.  

**Abdirihman’s Reflection**: I learned that sleep is a wide topic and can be explored in a multitude of ways. Sleep can be directly linked to mental health, which can cause negative effects on someone’s sleep patterns. This project satisfied my craving to work with real data and create a project that will help everyone understand the value of sleep. I learned that working with datasets can be tedious and you need to have patience when conducting research. At times I felt frustrated due to the lack of datasets with at least 200 rows. I felt that we were not going to be able to find a dataset that met all of our standards. However, with patience, we were able to find the right datasets for our project. In the future, I would try to better organize our datasets and try to merge other datasets together to widen our results. This project allowed me to stretch my creative thinking and think about ways to properly show off our results.

## Appendix 3: Use of Envisioning Cards

The envisioning cards we used were Direct Stakeholders, Reappropriation, Value Tensions, and Choose Desired Values. We used these envisioning cards to understand who is being affected by our study and how they are affected. The reappropriation card, to understand the effect our project would have on communities who replicate our study. The direct stakeholders, to understand the lives being impacted by our project. Finally, the value tensions/choose desired values to understand how we can benefit other college students who view our project. 
