Police Data Analysis Project
Project Overview

This project aims to analyze police stop data to uncover insights about traffic violations, searches, and demographic patterns. Using Python and libraries like Pandas,I cleaned, processed, and analyze the dataset to answer meaningful questions.

The goal is to explore patterns such as which gender is stopped more often, search probabilities during stops, and distributions of stop durations and ages.                                       


Questions & Analysis

1) Remove columns that only contain missing values

Objective: Clean the dataset by removing columns with no information.

Method: Use df.dropna(axis=1, how='all') to remove empty columns                                                      
2) For Speeding, were Men or Women stopped more often?

Objective: Compare the frequency of speeding stops between genders.

Method: Filter rows where violation == 'Speeding' and count occurrences for gender.                    
3) Does gender affect who gets searched during a stop?

Objective: Identify whether male or female drivers are more likely to be searched.

Method: Group data by gender and calculate the percentage of stops where search_conducted == True.

4) What is the mean stop_duration?

Objective: Determine the average duration of stops.

Method: Convert stop_duration to numeric if needed, then use df['stop_duration'].mean().

5) Compare the age distributions for each violation

Objective: Analyze how age varies across different types of violations.

Method: Group data by violation and visualize using boxplots or histograms.