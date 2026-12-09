# DSAN 6000 Project: Sculpture Classification
### Fine-tuning a model to classified Buddhism sculpture by its origin
#### Author: Petra Chuenarrom

# About the Project

Classifying the newly found archeological artifacts usually required experts which will be precise but take times. This project aimed to shorten the time in making a primary classification using the existed data with accurate classification. Though we believe the classification from experts will always be needed, this could not only shorten time but assisted the research team in reaching out to the experts of a specific area easier with model's primary classification

### Defining Success

#### Task of the project

A multi-class image classification. The model will fine-tuning a pre-trained model on a dataset so it could take a photo of a Buddhist sculpture and predict origin by the art styles. 

**The success criteria are as follow**
- 75% success rate in classified the test set into the correct group.
- 50% success rate for each classification group individually.
  - There are some rare classes of Buddhism sculpture, such as sculpture from older civilization where we have less amount of artifacts. These classification of image into this class can be extremely misclassified but still not contribute a lot to the overall unsuccessful rate of entire dataset. So, we also set success expectation onto individual groups.
- There are patterns in errors
  - For classification that are unsuccessful, we should be able to see why. The reason should be in recognizable pattern that could furthermore fine-tuning the model in the future if more data is available, or be explainable with more knowledge about the artifacts. 

### Scope of the Project

- Data used for training and testing will only be from the online collection of museums and research centers. The classification will only covered Buddhism in South Asia, East Asia, and Southeast Asia due to the inadequate amount of data from other regions.
- The project aimed to only classified by the region with no regards to the period. Sculptures from two historic civilizations will be classified as the same class if the present-day region is the same place.

# Dataset

### Dataset sources

The following are list of collection we have gathered images of sculptures. 
- Online collection
  - Tsz shan monastery buddhist art museum, Hong Kong
  - The Metropolitan Museum of Art, New York
  - Staatliche Museen zu Berlin, Germany
  - Rietberg Museum, Zurich, Switzerland
  - Tibet Museum, Gruyères, Switzerland
  - Asian Art Museum, San Francisco
  - National Museum of Asian Arts, Washington, D.C.
 
- Online Database
  - Online database ColBase by National Institutes for Cultural Heritage, Japan

### Access Dataset

Images are in folder ```image```. The data are images of Buddhism Sculpture across collections, named following the index in ```sculpturesData.csv```

### Notes on Artifacts Origin

It is noteworthy that though all collection are open-source, some of the artifacts are in the museums or private collections which had controversy over the legitimacy of artifact's origin. Some artifacts maybe under the request for repatriation to its home country due to the history of them being looted or illegally sold. Some museums and collections have refused repatriation or have histories of refusing repatriation. By using the data from their online collection, we do not support the refusal of repatriation for artifacts with illegitimate origin by any means. 

## Data Audit

### Summary of Data

After gathering all data and filter them to only Buddhism related data and removing, we have 1948 images across 10 classes. The distributions are as follows

| Origin | Number of Data |
| -------- | -------- |
| China    |801   |
| Myanmar  |304   |
|Thailand     |166|
|Japan        |135|
|India        |127|
|Gandhara     |122|
|Tibet        |107|
|Indonesia     |87|
|Nepal         |63|
|Cambodia      |36|

#### Bias

- Majority of dataset are artifacts in collection of museums in the United States or Europe which may favor a certain style more. For example, there will be more gold, decorated, undamaged sculptures than plain wooden ones. We can seek more balance in styles via sourcing from collection in Asia but there are also difference in image quality which can cause another bias as well.
- As we have noted in the previous section, some of the artifacts have ambiguity on its origin. As many of them have been sold through several hands, some are illegally, there existed cases where the museum or collection can not be certain of the origin

---

# Method & Result

The model is using CNN Resnet-50 and fine-tuning it using our own dataset. In splitting dataset, we split each classes to ensure that every classes will have data for training, validating, and testing. The split distribution is as follows

|Origin |train  |val  |test|
|--- |---  |---  |---|      
|China        |480  |160   |161|
|Myanmar     |182  |60  |62|
|Thailand    |99  |33  |34|
|Japan       |81 |27 |27|
|India       |76 |25  |26|
|Gandhara     |73  |24  |25|
|Tibet        |64  |21  |22|
|Indonesia   |52 |17  |18|
|Nepal       |37  |12   |14|
|Cambodia    |21 |7   |8|

--- 

The goal of this project is to also develop a method that could increase the accuracy of the model, we also performed diffrent methods to find the best possible one. The methods are as follows

1. Using original images for training
2. Using images that have went through background removal process
3. Classified images by their posture before training. 

---
### Using Original Images

#### Result

The success rate overall is 70.78%
and the accuracy percentage across each classes are as follows

|class  |      F1 Score|
|---|---|
|Cambodia    |0.14|
|China         |0.83|
|Gandhara     |0.65|
|India          |0.52|
|Indonesia        |0.62|
|Japan    |0.59|
|Myanmar    |0.87|
|Nepal        |0.00|
|Thailand     |0.58|
|Tibet        |0.51|

---

### Background Removal

This method was performed with the idea that artifacts from a collection such as Tibet Museum are images that was taken with the same background and all images are sculpture from one origin. This means the model can use background as a reasonings behind classification. Therefore, we neutralized bacground to improve the model.

#### Result

The overall accuracy dropped to 69.27% which means the background has been helping in the first method. For each classes, there are classes that improve despite the overall accuracy decrease. The F1 score are as follows

|class  |      F1 Score|
|---|---|
|Cambodia    |0.33|
|China         |0.83|
|Gandhara     |0.58|
|India          |0.36|
|Indonesia        |0.67|
|Japan    |0.61|
|Myanmar    |0.85|
|Nepal        |0.27|
|Thailand     |0.51|
|Tibet        |0.50|

---

### Training separately with posture

In this one, we are only looking at the sitting and standing sculptures. Then, only observed the result for Chinese and Myanmar sculptures due to the lack of data for other classes. 

#### Result

**Chinese Sculptures**

|posture  |      F1 Score|
|---|---|
|All Posture    |0.83|
|Sit    |0.73|
|Stand    |0.77|


**Burmese Sculptures**

|posture  |      F1 Score|
|---|---|
|All Posture    |0.85|
|Sit    |0.70|
|Stand    |0.86|

We can see that the accuracy dropped when we grouped by the posture first for both classes. However, with the drop in number of data, we also can't conclude about the efficiency of this method and more dataset will be required. 

---

# Failure Analysis



---

# Demo

![Demo Video](/demo.mp4)

---

# Limitation

---

# Future Works













## Failure Analysis

- Shape-focus
  - Currently the model is focusing on the outline shape more than the details. Thus, sculpture with similar outline shape get misclassified despite a strong difference in other details
  - Example: These two Thai sculpture has a more round-shape face (period-specific style), which is similar to Japanese-style sculpture. It get classified as a Japanese Sculpture.
    ![Project Screenshot](./FailureExample.png)
  - Improvement Plan
    - Having another classification prior to origin classification. This new classification will group sculptures by parts (only head, only body, full sculpture, group sculpture). We hope that this additional classification will make the model able to learn the difference across origin classes better.
    - Improving Image cropping to have less outline being significant. 
- Speed
  - Currently CNN is taking about 1 hour to train on CPU, we will try to use Faster-CNN for check-in 3

For this check-in, we did some changes into the dataset and compare the efficiency to the previous part. First, background changing, this will drive the model to relied less on certain background that could potentially be a pattern across regions. Another is to classified artifacts into a group of posture first then make prediction. This was to eliminate the model predicting on certain posture that could be popular in one region rather than the art styles. The result are as follows. 

#### Background Changing
We have attempted to remove the background from all images using `rembg` library which creating `.png` files for every images. This was done to ensure that the model are not classifying the background color. 

When only background color have changed, the overall accuracy has dropped to approximately 69%. The following is the current accuracy of each classes. 

|class  |      precision|
|---|---|
|Cambodia     |0.30|
|China         |0.81|
|Gandhara     |0.61|
|India          |0.38|
|Indonesia        |0.62|
|Japan    |0.68|
|Myanmar    |0.87|
|Nepal       |0.38|
|Thailand     |0.50|
|Tibet       |0.46|

Although there are classes that the precision improved, there are also classes that the precision dropped. This means that the previous model is using the background as assistant in prediction. Therefore, even though this reduce the accuracy of the models, it show us the method that could lead to the more accurate if we have larger number of data. 

---
#### Specific Posture Grouping

Another changed that we have made was classifying artifacts into group of posture first, then train each group separately. After classify by posture group, only two groups are large enough to porceed with training: sitting figures (744 items), and standing figures (527 items)

In both cases, we only focus on the accuracy of China class since this class is the only class that is large enough for us to relied on the percision.

|Posture  |precision|
|---|---|
|Sit     |0.75|
|Stand  |0.83|

We can see here for the standing, there are small improvement for this class. However, the difference wasn't significant. Thus, the model did not utilize the posture to help with the prediction. 

---

From these two changes, we can derived at the better method of training the model which is to remove the background but it is not necessary to classified by posture. 
