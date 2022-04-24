# Description
This week's assignment pertained to basic neural networks (autoencoders and CNNs) for use in two fundamental image processing tasks (compression and classification).

# Objective
The objective of this ICP was to use the provided example code for compression/classification on our own image dataset and report the results.

# Design/Implementation
In order to maximize the time available for our final project, I decided to keep this ICP as simple as possible. After researching some easily accessible image datasets, I decided to use Fashion MNIST (keras.datasets.fashion_mnist).  This dataset consists of 70k gray-scale images of 10 categories of clothing items.  I have displayed several examples of each clothing type in the provided screenshots.

Since this dataset closely resembles the original MNIST, I kept all parameters the same to compare results across the two datasets.  The loss and accuracy metrics seem very strong, but not as strong as the original MNIST dataset.  There are a couple likely reasons for this.  First, there is more variation within categories - for example, two shirts may have completely different patterns.  The model needs to recognize the outer shape of each object and effectively ignore the patterns within that shape.  Secondly, some of the categories are more similar than others - for example, T-Shirts, Pullovers, Coats, and Shirts all take the same approximate shape (of the human torso), and this is tougher for a model to distinguish.

With that said, the autoencoder achieved a final loss on the validation set of 0.0146, and the decoded images are generally recognizable as the originals. The CNN achieved a final validation accuracy of 88.84%, which I think is impressive, given the points I addressed above.

# Screenshots
- Results:
    - Autoencoder: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_results_autoencoder.png
    - Autoencoder Images: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_autoencoder.png
    - CNN: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_results_cnn.png
- Image Examples:
    - T-Shirt/Top: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_0tshirttop.png
    - Trouser: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_1trouser.png
    - Pullover: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_2pullover.png
    - Dress: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_3dress.png
    - Coat: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_4coat.png
    - Sandal: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_5sandal.png
    - Shirt: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_6shirt.png
    - Sneaker: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_7sneaker.png
    - Bag: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_8bag.png
    - Ankle Boot: https://github.com/zbutton314/CS-5560/blob/main/Lab11/screenshots/ICP11_images_9ankleboot.png


# Video
N/A

# Conclusion
This new MNIST dataset was built to mimic the original data exactly, so that any Python code built around them could be used interchangeably.  However, fashion_mnist is more complex than mnist, which results in slightly weaker performance metrics with these basic model architectures.  Firstly, the autoencoder lost much of the clothing's pattern information within the general object outlines.  This means that the final images were still fairly recognizable, but the details had been scrubbed out.  Secondly, the CNN classifier performed well at identifying clothing types, although it was a more difficult proposition than handwritten numbers.