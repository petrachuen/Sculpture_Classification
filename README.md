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
2. Using images that have went through
https://github.com/user-attachments/assets/9a684a84-e2e4-4144-8615-5a6c92edf1b1
background removal process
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

To do this, we remove the background from all images using `rembg` library which creating `.png` files for every images.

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

In this one, we are training each sculpture posture separately. Then, only observed the result for Chinese and Myanmar sculptures due to the lack of data for other classes. After classify by posture group, only two groups are large enough to porceed with training: sitting figures (744 items), and standing figures (527 items)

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

# Demo

![Demo Video](demo.mp4)

---

# Limitation

- Data Amount
  - At the current state of less than 2,000 images in total, the efficiency and accuracy of the model can still be improve with the increase of data amount. 
- Cultural Influence among regions
  - Among countries in Asia, there are cultural influences across regions throughout time. For example, the spread of Ghandara sculpture in Southeast Asia, or Chinese influence within east asia. There can be a blur line between classes which limit the accuracy of the classification

---

# Future Works

- Properly define ```Origin```
  - As mentioned, the cultural influence and the relocation of sculpture result in the ambiguous classificaciton. Therefore, we need to define ```origin``` better, whether it's art style origin, the constructing location, or the current location. This would need consultation with the experts to improve.

- Developing User Interface
  - The current model is not user-friendly, especially considering that the target users for this model is 
