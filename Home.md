Welcome to the diabetes-prediction wiki!
Predict the diabetes by building a model using the diabetes dataset and lower the total cost of misclassification of the test dataset in diabetes dataset.


 
“Diabetes can strike anyone, from any walk of life.And it does – in numbers that are dramatically increasing. In the last decade, the cases of people living with diabetes jumped almost 50 percent – to more than 29 million Americans. Worldwide, it afflicts more than 380 million people. And the World Health Organization estimates that by 2030, that number of people living with diabetes will more than double. Today, diabetes takes more lives than AIDS and breast cancer combined -- claiming the life of 1 American every 3 minutes. It is a leading cause of blindness, kidney failure, amputations, heart failure and stroke.”
 









By 
**Abhijeet Rathore**          































**Contents:**

**1 Approach**
**•	summary of the dataset.**
**•	Data cleaning.**
**•	Feature Selection.**
**•	Classification and classification algorithm.**
**•	C5.0 algorithm**

**2 Performance of the model**


3 References 



























The approach :

In most of the environments the preliminary step before we start analyzing the data is to collect the data and set up a business analytics problem by deriving meaningful insights from the data.In this particular case we were already provided with the data and also the problem to work on and the objectives clearly defined.

Now the data is landed at the staging area, the next step is to try and understand the data. We will look at the variables and values, data types and Clarify the question we want to answer, Identify the information necessary to answer the question, Determine what information is available and what is not available.

So now that we are clear lets look at the data and understand the variables.
Look at the dataset
#View(daibdata)

 


#summary(Custom.Diabetes.Dataset) 

pregnancies     plasma.glucose  blood.pressure   triceps.skin.thickness    insulin           bmi       
Min.   : 0.000   Min.   :  0.0   Min.   :  0.00   Min.   : 0.00          Min.   :  0.0   Min.   : 0.00  
 1st Qu.: 1.000   1st Qu.: 99.0   1st Qu.: 62.00   1st Qu.: 0.00          1st Qu.:  0.0   1st Qu.:27.30  
 Median : 3.000   Median :117.0   Median : 72.00   Median :23.00          Median : 30.5   Median :32.00  
 Mean   : 3.845   Mean   :120.9   Mean   : 69.11   Mean   :20.54          Mean   : 79.8   Mean   :31.99  
 3rd Qu.: 6.000   3rd Qu.:140.2   3rd Qu.: 80.00   3rd Qu.:32.00          3rd Qu.:127.2   3rd Qu.:36.60  
 Max.   :17.000   Max.   :199.0   Max.   :122.00   Max.   :99.00          Max.   :846.0   Max.   :67.10  
 diabetes.pedigree      age         diabetes  
 Min.   :0.0780    Min.   :21.00   false:500  
 1st Qu.:0.2437    1st Qu.:24.00   true :268  
 Median :0.3725    Median :29.00              
 Mean   :0.4719    Mean   :33.24              
 3rd Qu.:0.6262    3rd Qu.:41.00              
 Max.   :2.4200    Max.   :81.00           

#str(Custom.Diabetes.Dataset)

data.frame':    768 obs. of  9 variables:
 $ pregnancies           : int  6 1 8 1 0 5 3 10 2 8 ...
 $ plasma.glucose        : int  148 85 183 89 137 116 78 115 197 125 ...
 $ blood.pressure        : int  72 66 64 66 40 74 50 0 70 96 ...
 $ triceps.skin.thickness: int  35 29 0 23 35 0 32 0 45 0 ...
 $ insulin               : int  0 0 0 94 168 0 88 0 543 0 ...
 $ bmi                   : num  33.6 26.6 23.3 28.1 43.1 25.6 31 35.3 30.5 0 ...
 $ diabetes.pedigree     : num  0.627 0.351 0.672 0.167 2.288 ...
 $ age                   : int  50 31 32 21 33 30 26 29 53 54 ...
 $ diabetes              : Factor w/ 2 levels "false","true": 2 1 2 1 2 1 2 1 2 2 ...








Data Cleaning:

After looking at the data with afore executed R commands we noticed that there are some missing  values in certain variables and these values are represented by zero in the dataset.
Now we are going to run a quick check to see whether the missing values are represented in any other way (usually NA values) though a quick scan at the data gives the informartion that there are no other way. But let us quickly check for NA values.

checking NA values..
#table(is.na(Custom.Diabetes.Dataset))
FALSE 
 6912 

So now we can conclude that there are no Na values in our dataset.

As we know that certain values in our dataset is found to have 0 values which is not making much sense, how ???
we asked ourseleves the question can anybody's blood pressure be zero??
and we got the answer: “A dead body has a blood pressure of about zero”.So it really doesn't make sense to keep blood pressure values as zero value.

Let's have a look at another variable which is “BMI” (bmi).
Body mass index is an approximate measure of whether someone is over- or underweight, calculated by dividing their weight in kilograms by the square of their height in metres.
So we can infer that it is reasonable that these values in all the variables should be changed so that it makes a practical sense in some way to us.


This process of removing or changing the missing values from the data with some sensible values is a part of data cleaning process infact it is one of the important step.
Let us give a brief introduction of what data cleaning is and why it is mportant.

                                                   There are various ways in which data is entered and stored. Sometimes it is possible that it can get stored incorrectly or entry is not made according to the set parameters, for example measurement parameters. Sometimes entry is not even made. Now to target such inaccuracy and discrepency in the record, data cleaning is done so that data makes sense and all the entries in the data at most indentifies with other entries to resonable extent. The diabetes dataset a zero blood pressure does not make much sense.

There are many methods to treat missing values, they are deletion, Mean/ Mode/ Median Imputation, Prediction Model, KNN Imputation.
We can use choose which method we want to use depending on our data.
                                                           For diabetes dataset we are going to replace the missing values with medain values. Why ?? . The idea is to change or employ with known values so that it helps us in somewhat proper estimation.  


#new_data=Custom.Diabetes.Dataset
#new_data[new_data$pregnancies==0,1]=median(new_data$pregnancies)
#new_data[new_data$plasma.glucose==0,2]=median(new_data$plasma.glucose)
#new_data[new_data$blood.pressure==0,3]=median(new_data$blood.pressure)
#new_data[new_data$triceps.skin.thickness==0,4]=median(new_data$triceps.skin.thicknes)
#new_data[new_data$insulin==0,5]=median(new_data$insulin)
#new_data[new_data$bmi==0,6]=median(new_data$bmi)
#new_data[,9]= as.factor(new_data[,9])

Now after replacing them with median values we will again see what difference did it make.

#summary(new_data)

pregnancies     plasma.glucose   blood.pressure   triceps.skin.thickness    insulin            bmi        diabetes.pedigree
Min.   : 1.000   Min.   : 44.00   Min.   : 24.00   Min.   : 7.00          Min.   : 14.00   Min.   :18.20   Min.   :0.0780   
1st Qu.: 2.000   1st Qu.: 99.75   1st Qu.: 64.00   1st Qu.:23.00          1st Qu.: 30.50   1st Qu.:27.50   1st Qu.:0.2437   
Median : 3.000   Median :117.00   Median : 72.00   Median :23.00          Median : 31.25   Median :32.00   Median :0.3725   
Mean   : 4.279   Mean   :121.66   Mean   : 72.39   Mean   :27.33          Mean   : 94.65   Mean   :32.45   Mean   :0.4719   
3rd Qu.: 6.000   3rd Qu.:140.25   3rd Qu.: 80.00   3rd Qu.:32.00          3rd Qu.:127.25   3rd Qu.:36.60   3rd Qu.:0.6262   
Max.   :17.000   Max.   :199.00   Max.   :122.00   Max.   :99.00          Max.   :846.00   Max.   :67.10   Max.   :2.4200   
age         diabetes  
Min.   :21.00   false:500  
1st Qu.:24.00   true :268  
Median :29.00              
Mean   :33.24              
3rd Qu.:41.00              
Max.   :81.00     
We have observed that it did not make a significant difference  so  we can go ahead.
We are given that which data points should be used as training set and which ones to be used
as test set.

selecting train data and test data

 
train_data=new_data[1:700,]
test_data=new_data[701:768,] 







The next step is feature selection :

what is feature selection and why it is required?

For easy understanding we can say that feature selection is  dicovering those features which will give us maximum information and insights from our data. Process of choosing only those features  is termed as feature selection. Also as features increases data increases exponentially. More the data more will be the complexity. If our dataset has 1000 variables we can reduce them to 300 – 400 or may be less.
                                                             Though our diabetes dataset does not contain many variables it would be beneficial  for us to select few which gives more insights about the data. We have used pearson correlation method.





Feature Selection
#cor(Custom.Diabetes.Dataset,use="everything",method = c("pearson"))

We already know that it is a classification problem because eventually we have to answer with either “Yes” or “No”. 
Now what is classification: Classification consists of predicting a certain outcome based on the given input. In order to predict the outcome the algorithm processes a training set containing a set of attributes and the respective output. The algorithm tries to discover relationships between the attributes that would make it possible to predict the outcome,next the algorithm is given a dataset not seen before called the prediction set  (test set) which contain the same set of attributes except for the prediction attribute not yet known.

Now that all the necessary preconditions are met.
We can go ahead and prepare the model with selection of apt classification algorithm.
We have chosen C5.0  algorithm to build our model.


The C5.0 decision tree algorithm
There are numerous implementations of decision trees, but one of the most well-
known is the C5.0 algorithm. This algorithm was developed by computer scientist J.
Ross Quinlan as an improved version of his prior algorithm, C4.5, which itself is an
improvement over his ID3 (Iterative Dichotomiser 3) algorithm. 
The C5.0 algorithm has become the industry standard for producing decision trees,
because it does well for most types of problems directly out of the box. 


Choosing the best split

The first challenge that a decision tree will face is to identify which feature to split
upon.  we looked for feature values that split the data in
such a way that partitions contained examples primarily of a single class. If the
segments of data contain only a single class, they are considered pure. There are
many different measurements of purity for identifying splitting criteria.
C5.0 uses entropy for measuring purity. The entropy of a sample of data indicates
how mixed the class values are; the minimum value of 0 indicates that the sample is
completely homogenous, while 1 indicates the maximum amount of disorder. 

The definition of entropy is specified by:

Entropy ( S ) = ∑ − p i log 2 ( p i )
i = 1
[ 125 ]Divide and Conquer – Classification Using Decision Trees and Rules
In the entropy formula, for a given segment of data (S), the term c refers to the
number of different class levels, and p i refers to the proportion of values falling into
class level i. For example, suppose we have a partition of data with two classes: red
(60 percent), and white (40 percent). We can calculate the entropy as:
> -0.60 * log2(0.60) - 0.40 * log2(0.40)
[1] 0.9709506
We can examine the entropy for all possible two-class arrangements. If we know the
proportion of examples in one class is x , then the proportion in the other class is 1 - x .
Using the curve() function, we can then plot the entropy for all possible values of x :
> curve(-x * log2(x) - (1 - x) * log2(1 - x),
col="red", xlab = "x", ylab = "Entropy", lwd=4)
This results in the following figure:
As illustrated by the peak in entropy at x = 0.50 , a 50-50 split results in the
maximum entropy. As one class increasingly dominates the other, the entropy
reduces to zero.
Given this measure of purity, the algorithm must still decide which feature to split
upon. For this, the algorithm uses entropy to calculate the change in homogeneity
resulting from a split on each possible feature. The calculation is known as
information gain. The information gain for a feature F is calculated as the difference
between the entropy in the segment before the split (S 1 ), and the partitions resulting
from the split (S 2 ):
InfoGain ( F ) = Entropy ( S 1 ) − Entropy ( S 2 )
The one complication is that after a split, the data is divided into more than one
partition. Therefore, the function to calculate Entropy(S 2 ) needs to consider the total
entropy across all of the partitions. It does this by weighing each partition's entropy by
the proportion of records falling into that partition. This can be stated in a formula as:
n
Entropy ( S ) = ∑ w i Entropy ( P i )
i = 1
In simple terms, the total entropy resulting from a split is the sum of entropy
of each of the n partitions weighted by the proportion of examples falling in that
partition (w i ).
The higher the information gain, the better a feature is at creating homogeneous
groups after a split on that feature. If the information gain is zero, there is no
reduction in entropy for splitting on this feature. On the other hand, the maximum
information gain is equal to the entropy prior to the split. This would imply the
entropy after the split is zero, which means that the decision results in completely
homogeneous groups.The previous formulae assume nominal features, but decision trees use informationgain for splitting on numeric features as well. A common practice is testing various splits that divide the values into groups greater than or less than a threshold. This
reduces the numeric feature into a two-level categorical feature and information gain
can be calculated easily. The numeric threshold yielding the largest information gain
is chosen for the split.Though it is used by C5.0, information gain is not the only
splitting criterion that can be used to build decision trees.
Other commonly used criteria are Gini index, Chi-Squared
statistic, and gain ratio.





Making the model

library(caret)
cntrl_1=trainControl(method = "cv",number=10)
model7 = train(diabetes~age,pregnancies,plasma.glucose,triceps.skin.thickness,insulin, data = train_data, method="C5.0", trControl = cntrl_1, metric = "Kappa")
pred_model7=predict(model7,newdata=test_data)
conf=confusionMatrix(pred_model7,test_data$diabetes)
conf
table(pred_model7,test_data$diabetes)
plot(model7)
cost = 150 *conf$table[2] + 50 * conf$table[3]
cost
conf$overall[1]
conf$overall[2]




Performance of the model

> conf
Confusion Matrix and Statistics

          Reference
Prediction FALSE TRUE
     FALSE    38   11
     TRUE      3   16

               Accuracy : 0.7941          
                 95% CI : (0.6788, 0.8826)
    No Information Rate : 0.6029          
    P-Value [Acc > NIR] : 0.0006442       

                  Kappa : 0.5471          
 Mcnemar's Test P-Value : 0.0613688       

            Sensitivity : 0.9268          
            Specificity : 0.5926          
         Pos Pred Value : 0.7755          
         Neg Pred Value : 0.8421          
             Prevalence : 0.6029          
         Detection Rate : 0.5588          
   Detection Prevalence : 0.7206          
      Balanced Accuracy : 0.7597          

       'Positive' Class : FALSE           

> table(pred_model7,test_data$diabetes)

pred_model7 FALSE TRUE
      FALSE    38   11
      TRUE      3   16
> plot(model7)
> cost = 150 *conf$table[2] + 50 * conf$table[3]
> cost
[1] 1000
> conf$overall[1]
 Accuracy 
0.7941176 
> conf$overall[2]
   Kappa 
0.547098 


>


 


Coclusion 
We have created a confusion matrix and calculated the cost associated with misclassification and it  has been mentioned in the above images of output.
The cost of misclassification calculated after running the code is 1000 which is ok and we can go ahead with this model.
Note : There were several models built this model gave lowest classification error.


		



References:

Lantz_Machine_Learning_with_R_2013.
Subhasis Das Gupta's Praxis Presentations.
Wikipedia
Google, Youtube.






