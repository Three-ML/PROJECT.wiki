#  General Introduction* 
The "Brain Tumor Segmentation using UNET" project is a cutting-edge deep learning tool that uses the UNET architecture to precisely segment brain tumors from MRI scans. In medical imaging, brain tumor segmentation is a critical task that provides crucial information for diagnosis, therapy planning, and monitoring tumor progression. With an encoder-decoder structure that effectively captures an image's fine details as well as its context, the UNET model utilized in this study is especially made for biomedical image segmentation. Because of its dual capabilities, it works especially well for jobs like tumor segmentation that call for exact border delineation.

The Brain Tumor Image Segmentation (BraTS) dataset, which consists of MRI images with marked tumor locations, is one of the publicly accessible datasets used in the research. To get them ready for model training, these datasets go through preprocessing procedures including normalizing intensity values and shrinking photos to a standard shape. During the training phase, the preprocessed images are fed into the UNET model, the loss is calculated using metric such as dice coefficient, and the model's weights are optimized via backpropagation. To make sure the model learns to segregate tumor regions appropriately, the training is done over several epochs.

Metrics like the precision, recall, and Dice coefficient are used to assess the model's performance on an independent test set after training. The model's accuracy and dependability in brain tumor segmentation are evaluated quantitatively by means of these criteria. All phases of the workflow, including data loading, model definition, training, and evaluation, have thorough scripts included in the project repository. It also offers tools to visualize the segmentation outcomes and contrast them with ground truth labels, making a comprehensive evaluation of the model's performance easier.

## 1.2 Objective of the Project
The “Brain Tumor Segmentation using UNET” has great therapeutic significance since it improves tumor localization precision, which is essential for surgical planning and targeted treatments. Additionally, it automates a labor-intensive process that is traditionally done by hand, which lessens radiologists' workload and boosts the effectiveness of medical imaging analysis. This project provides an excellent foundation and a useful tool for future developments for medical image analysis researchers and developers.

### Introduction
What is machine learning?
 Machine Learning is a branch of Artificial Intelligence that enables algorithms to uncover hidden patterns within datasets, allowing them to make 
 predictions on new, similar data without explicit programming for each task. 
**Types of Machine Learning :**
Supervised Machine Learning  
Unsupervised Machine Learning  
Reinforcement learning


### Supervised Machine Learning

It is a type of Machine Learning in which the algorithm is trained on the labeled dataset.
There are three types of supervised learning :  
*  Regression  
*  Classification

### Unsupervised Machine Learning :   
It is a type of Machine Leaning where
the algorithm learns to recognize the patterns in the data without being
explicitly trained using labeled examples. Two main types of unsupervised
learning are :  
• Clustering  
• Dimensionality Reduction    


### PACAKAGES
**NumPy**
Stands for Numerical Python, and it is an open source Python Library that
provides support for large, multi-dimensional, arrays and matrices.  
**Pandas**
Pandas is a Python Library used for working with datasets. It has functions
for analyzing, cleaning, exploring and manipulating data.
**OpenCv**
It is a huge open source library for computer vison, machine learning, and
image processing.It can process images and videos to identify objects, faces
and even the handwriting of a human.

**TensorFlow**
It is a software library for Machine Learning and Artificial Intelligence. It can
be used across a range of task but is used mainly for training and inference
of neural networks.  
**Keras**
It is a high level, user friendly API used for building and training neural net-
works.It offers flexibility and the ability to run seamlessly on top of tensorflow.  
**scikit-learn**
It imports the shuffle function from sklearn.utils which is used to randomly
shuffle the datasets and sharing that the model doesn’t learn any order de-
pendend bias during training.  
****tqdm****
It allows for the generation of progress bars in Python. It is designed to have
minimal overhead, using algorithms to predict the remaining time and to skip
unnecessary iteration displays.  
**glob**
It is used for finding files aand directories matching a specified pattern like
.jpg for image files. This can cen be useful for loading datasets in a flexible
way  
## **Procedure for Implementing and Running the Code**  
**STEP-1: Setting Up the Environment:**  
 
* Install required libraries: TensorFlow, OpenCV, scikit-learn, NumPy, pandas, tqdm, and any other dependencies.  
* Ensure the GPU is enabled (if available) and TensorFlow is configured to use it.  
**STEP-2: Defining Global Parameters:**  

* Set the image dimensions (H=256, W=256).  
* Specify the dataset path (e.g., dataset_path = "D:/project"). 

 
**STEP-3: Data Preparation:**  

 > Directory Structure:  
* Create the images and masks directories inside your dataset path.  
* Place input images in images and corresponding ground truth masks in masks.  
> Split Dataset:  
* Use load_dataset to split the dataset into training, validation, and testing sets.  
> Preprocess Data:  
* Normalize images and masks and resize them to the specified dimensions (256x256).  
* Use tf_dataset to create TensorFlow datasets for training and validation.  
**STEP-4: Building the Model:**  

* Use the build_unet function to construct a U-Net architecture.  
* Compile the model with:  
> Loss: dice_loss.  
> Metric: dice_coef.  
> Optimizer: Adam with a learning rate (lr=1e-4).  
**STEP-5: Defining Callbacks:**  

* Set up callbacks such as ModelCheckpoint, ReduceLROnPlateau, EarlyStopping, and CSVLogger for monitoring and managing training progress.  
**STEP-6: Training the Model:**

* Train the model using the model.fit function:  
>  Provide the training and validation datasets.
>  Set the number of epochs (num_epochs).  
>  Pass the callbacks.  
**STEP-7: Saving the Model:**  

* Save the trained model in the files directory as model.keras.  
**STEP-8: Evaluating and Predicting:**  

* Load the Model:  
> Use tf.keras.models.load_model to load the saved model.  
* Iterate Over Test Set:  
For each test image:
> Preprocess the image and mask.  
> Predict the mask using the model.  
* Calculate Metrics:  
* Compute F1-score, Jaccard index, recall, and precision for each test image.  
* Store metrics in a CSV file (files/score.csv).  
**STEP-9: Saving Results:**  

* Save prediction outputs alongside the original image and mask for visual inspection in the results directory.  
**STEP-10: Output Metrics:**  

Print the overall F1-score, Jaccard index, recall, and precision.  
### Execution  
* Run the main script in two parts:  
1. Training: Ensure _name_ == "_main_" block trains and saves the model.  
2. Evaluation: Execute the evaluation part by commenting out the training block and ensuring CustomObjectScope is correctly set for model loading. 






