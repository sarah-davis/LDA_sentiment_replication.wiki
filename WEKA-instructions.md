### Step 0
Install the two packages that provide classifiers not default available in WEKA.

![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_packagemngr.png)
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_packages.PNG)

### Step 1
Open WEKA with console, or a terminal window (if in UNIX) and start WEKA with an increased HEAP size.

![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA.PNG)
### Step 2
Click on the "Explorer" tool.

![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_0.PNG)
### Step 3
Select the data you want to use.
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_1.PNG)
### Step 4
Select the type of classifier/ensemble method you want to use.
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_2.PNG)
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_3.PNG)

### Step 5
**IF** you selected an ensemble method click on the method you selected and a dialog box should appear. Otherwise, skip to step 7.
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_3_1.PNG)
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_4.PNG)

### Step 6
Select a classifier to go with your ensemble method.
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_4_1.PNG)
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_5.PNG)

### Step 7
Click on the More options... button and another dialog box appears.
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_5_1.PNG)
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_6.PNG)

Deselect everything except for "Output model" and "Output per-class stats". The click on "Evaluation metrics..." and deselect everything except for "Correct", "Incorrect", "TP rate", "FP rate", "Precision", "Recall", and "F-measure".
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_7.PNG)

### Step 8
Click on "Start" and the results should appear in the white box.
![](https://github.com/sarah-davis/LDA_sentiment_replication/blob/main/documentation/images/WEKA_8.PNG)