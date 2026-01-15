# A Conceptual Study of Image Preprocessing Techniques Applied to the Fashion-MNIST Dataset

## Introduction

This project is about image preprocessing. In this project I worked with Fashion MNIST dataset. The main aim was to understand how preprocessing helps before applying any machine learning model. Preprocessing is very important because raw images can have noise, different sizes, and other problems that can affect the performance of models.

I implemented different preprocessing techniques step by step using a Jupyter notebook. Each cell in the notebook shows one preprocessing step with proper explanations and visualisations. This helped me understand what each preprocessing method does and why its needed in real world applications.

## Why Fashion-MNIST Dataset?

Fashion-MNIST is a popular dataset for machine learning. It contains 70,000 grayscale images of clothing items like tshirts, trousers, shoes etc. Each image is 28x28 pixels which makes it easy to work with. The dataset is quite simple but its good for learning because it has similar structure to the famous MNIST digit dataset.

I chose this dataset because:
- Its easy to download and use
- Good for understanding preprocessing without too much complexity
- Widely used in academics so there is lot of reference material
- Already in grayscale so I can focus on preprocessing techniques

## What is Image Preprocessing?

Image preprocessing is the process of preparing raw images before using them for training machine learning models. Raw images can have many issues like:
- Different sizes
- Noise and unwanted artifacts
- Wrong pixel ranges
- Poor contrast
- Not centered properly

Preprocessing solves these problems and makes sure all images are in a standard format. This helps machine learning models train faster and perform better. Its like cleaning and organizing data before analysis.

## Preprocessing Steps Implemented

In this project I implemented the following preprocessing steps one by one:

### 1. Loading the Dataset
First step is to load the Fashion-MNIST dataset. I used tensorflow keras library which makes it very easy to load. The dataset is automatically downloaded and split into training and test sets.

### 2. Image Resizing
Fashion-MNIST images are already 28x28 pixels but in real projects images come in different sizes. So resizing is important to make sure all images have same dimensions. In this project I kept 28x28 because thats the standard size for Fashion-MNIST.

### 3. Grayscale Verification
Fashion-MNIST is already grayscale but in real projects you might have color images. Grayscale conversion reduces the complexity because instead of 3 channels (RGB) you have only 1 channel. This makes computation faster.

### 4. Noise Reduction
Images can have noise due to camera quality or other factors. I used Gaussian filter to smooth the image and reduce noise. This technique blurs the image slightly but removes unwanted pixel variations.

### 5. Pixel Value Scaling
Original images have pixel values from 0 to 255. I scaled them to 0 to 1 range. This is called normalization and it helps neural networks train better because small values are easier to work with.

### 6. Data Normalization (Z-score)
This step involves subtracting mean and dividing by standard deviation. It centers the data around zero with unit variance. This is different from scaling and helps improve model convergence.

### 7. Contrast Enhancement
Sometimes images have poor contrast which makes features hard to see. I used histogram equalization to improve contrast. This spreads out the pixel intensity values to make the image more clear.

### 8. Image Centering
This step shifts the image so that the center of mass is at the center of the image. This is important because it ensures consistent positioning of objects in all images which helps in better pattern recognition.

### 9. Border Padding
Finally I added padding around the image borders. Padding helps preserve edge information when applying convolution operations later. It also makes sure no information is lost at the borders.

## Libraries Used

I used the following python libraries in this project:

- **numpy**: For numerical operations and array manipulations
- **matplotlib**: For creating visualizations and plots
- **tensorflow**: For loading Fashion-MNIST dataset (keras module)
- **scikit-image**: For image processing operations like filters
- **scipy**: For advanced operations like center of mass calculation

All these libraries are commonly used in data science and machine learning projects.

## How to Run This Project

### Step 1: Install Python
Make sure you have Python installed on your computer. I used Python 3.8 but any version above 3.7 should work fine.

### Step 2: Install Required Libraries
Open terminal in VS Code and navigate to the project folder. Then run:

```
pip install -r requirements.txt
```

This will install all the required libraries mentioned in requirements.txt file.

### Step 3: Open the Jupyter Notebook
You can open the notebook in VS Code directly:

1. Open the file `fashion_mnist_preprocessing.ipynb` in VS Code
2. VS Code will automatically detect it as a Jupyter notebook
3. Make sure you have the Python extension installed in VS Code

Or you can use Jupyter Notebook/Lab:

```
jupyter notebook
```

Then navigate to the project folder and open `fashion_mnist_preprocessing.ipynb`.

### Step 4: Run the Notebook
Once the notebook is open:

1. Run each cell one by one to see the outputs
2. You can run all cells at once using "Run All" option
3. Each cell shows the preprocessing step with explanations
4. Visualizations appear right below each code cell

### Step 5: Check the Outputs
The notebook will create an `outputs/` folder and save all visualizations there. You can check this folder to see all the processed images.

## Project Structure

```
fashion_mnist_preprocessing/
│
├── fashion_mnist_preprocessing.ipynb    # Main Jupyter notebook with all code
│
├── outputs/                             # Folder where output images are saved
│
├── requirements.txt                     # List of required Python libraries
│
└── README.md                           # This file (project documentation)
```

## Results and Observations

After running the preprocessing pipeline I observed that:

- Gaussian filter smooths the image and reduces noise but also blurs edges slightly
- Histogram equalization significantly improves contrast making features more visible
- Centering ensures the object is in the middle which is good for consistency
- Padding adds extra space around borders which can be useful for certain operations

The final preprocessed image looks cleaner and more standardized compared to the original. This would definitely help if we were to train a neural network on this data.

## Conclusion

This project helped me understand the importance of image preprocessing. Before this I didnt realize how many steps are involved in preparing images for machine learning. Each preprocessing technique has its own purpose and together they make the data much better quality.

I learned that preprocessing is not just one step but a pipeline of multiple operations. The order of operations also matters because each step builds on the previous one. Using Jupyter notebook made it easy to see the results of each step immediately.

Overall this was a good learning experience and now I have better understanding of how to handle image data before feeding it to machine learning models. In future I can apply these techniques to other datasets and projects.

The notebook format is really helpful because you can see code, outputs, and explanations all in one place. Its much better than having separate files for everything.

## References

- Fashion-MNIST Dataset: https://github.com/zalandoresearch/fashion-mnist
- Scikit-image Documentation
- TensorFlow/Keras Documentation

---

*Project completed as part of PFAI course assignment*
