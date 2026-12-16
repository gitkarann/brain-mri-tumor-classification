# Brain MRI Tumor Classification Using Deep Learning

A deep learning project exploring how convolutional neural networks can classify brain MRI images into different tumor categories.

The project compares custom CNN architectures with a pre-trained ResNet50 model to understand how model architecture and transfer learning affect image classification performance.

## About the Project

The aim was to build an image classification system that can distinguish between four categories of brain MRI scans:

- Glioma tumor
- Meningioma tumor
- Pituitary tumor
- No tumor (normal)

I worked with TensorFlow and Keras to build, train and evaluate different models, starting with a basic CNN before experimenting with deeper architectures and transfer learning.

## Models Implemented

**1. Baseline CNN**

A custom CNN with three convolutional layers, max pooling and fully connected layers. This was used as the starting point for comparison.

**2. Deeper CNN with Adam**

An extended CNN architecture incorporating batch normalization, dropout and L2 regularization to explore improvements in generalization.

**3. Deeper CNN with SGD**

The deeper architecture was also trained using SGD to compare its performance against Adam.

**4. ResNet50 Transfer Learning**

A pre-trained ResNet50 model using ImageNet weights was used as a feature extractor. Its original convolutional layers were frozen, with additional dense layers added for the four-class classification task.

## Dataset and Preprocessing

The dataset contains brain MRI images divided into four classes.

The preprocessing and data preparation steps included:

- Checking and handling corrupted images.
- Resizing images to 128 × 128 for model training.
- Normalizing pixel values to the range [0, 1].
- Applying image augmentation, including rotation, shifting, flipping and zooming.
- Splitting the training data into training and validation subsets.

The test dataset was kept separate for model evaluation.

The dataset was provided for academic use. It is not included in this repository.

## Results

The following are the recorded test results from the notebook:

| Model | Test Accuracy |
|---|---:|
| Baseline CNN | 83.74% |
| Deeper CNN (Adam) | 72.95% |
| Deeper CNN (SGD) | 42.03% |
| ResNet50 | 73.43% |

The baseline CNN achieved the highest recorded test accuracy in these experiments.

ResNet50 performed better than the deeper CNN models using Adam and SGD, but did not outperform the baseline.

These results highlighted that a more complex architecture or transfer learning does not automatically guarantee better performance.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow
- Google Colab

## Project Structure

```text
brain-mri-tumor-classification/
│
├── notebooks/
│   └── brain_tumor_classification.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Running the Project

The notebook was developed using Google Colab.

1. Clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries.
4. Obtain the dataset from its original provider.
5. Update the dataset paths in the notebook.
6. Run the notebook cells in order.

## What I Learned

Working on this project helped me gain practical experience with:

- Building CNN architectures from scratch.
- Training and evaluating image classification models.
- Understanding overfitting and regularization.
- Comparing different optimization algorithms.
- Applying transfer learning using ResNet50.
- Evaluating models using accuracy, precision, recall and F1-score.

## Limitations and Future Improvements

There is still room to improve the models and evaluation process.

Some areas I would explore next include:

- Fine-tuning the pre-trained ResNet50 layers.
- Experimenting with EfficientNet and other architectures.
- Improving model generalization with more diverse data.
- Using Grad-CAM to understand which image regions influence predictions.
- Improving evaluation through more detailed error analysis.

## Disclaimer

This project is for educational and research purposes only. It is not a clinically validated diagnostic system and should not be used to make medical decisions.
