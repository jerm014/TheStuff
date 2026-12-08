# Project 2421: Data Augmentation
----

## Resources

**As references**:

* [tf.image](https://www.tensorflow.org/api_docs/python/tf/image)
* [stanford_dogs (TensorFlow Datasets)](https://www.tensorflow.org/datasets/catalog/stanford_dogs)
## Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, **without the help of Google**:

### General

* What is data augmentation?
* When should you perform data augmentation?
* What are the benefits of using data augmentation?
* What are the various ways to perform data augmentation?
* What is PCA color augmentation, and where does it come from?
## Requirements

### General

* Your files will be run with `python3` and use `tensorflow`, `tensorflow_datasets` and `matplotlib`
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* All your files must be executable

## Tasks
---
### 0. Flip

Write a function `def flip_image(image):` that flips an image horizontally:

- `image` is a 3D `tf.Tensor` containing the image to flip
- Returns: the flipped image

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `0-flip.py`


---
### 1. Crop

Write a function `def crop_image(image, size):` that performs a random crop of an image:

- `image` is a 3D `tf.Tensor` containing the image to crop
- `size` is a tuple containing the size of the crop
- Returns: the cropped image

```
$ cat _1-main.py
#!/usr/bin/env python3

import tensorflow as tf
import tensorflow_datasets as tfds
import matplotlib.pyplot as plt
crop_image = __import__('1-crop').crop_image

tf.random.set_seed(1)

doggies = tfds.load('stanford_dogs', split='train', as_supervised=True)
for image, _ in doggies.shuffle(10).take(1):
    plt.imshow(crop_image(image, (200, 200, 3)))
    plt.show()
$ ./_1-main.py
```

The script shows the cropped image.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `1-crop.py`


---
### 2. Rotate

Write a function `def rotate_image(image):` that rotates an image by 90 degrees counter-clockwise:

- `image` is a 3D `tf.Tensor` containing the image to rotate
- Returns: the rotated image

```
$ cat _2-main.py
#!/usr/bin/env python3

import tensorflow as tf
import tensorflow_datasets as tfds
import matplotlib.pyplot as plt
rotate_image = __import__('2-rotate').rotate_image

tf.random.set_seed(2)

doggies = tfds.load('stanford_dogs', split='train', as_supervised=True)
for image, _ in doggies.shuffle(10).take(1):
    plt.imshow(rotate_image(image))
    plt.show()
$ ./_2-main.py
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `2-rotate.py`


---
### 3. Contrast

Write a function `def change_contrast(image, lower, upper):` that randomly adjusts the contrast of an image:

- `image` is a 3D `tf.Tensor` representing the input image to adjust the contrast
- `lower` is a float representing the lower bound of the random contrast factor range
- `upper` is a float representing the upper bound of the random contrast factor range
- Returns: the contrast-adjusted image

```
$ cat _3-main.py
#!/usr/bin/env python3

import tensorflow as tf
import tensorflow_datasets as tfds
import matplotlib.pyplot as plt
change_contrast = __import__('3-contrast').change_contrast

tf.random.set_seed(0)

doggies = tfds.load('stanford_dogs', split='train', as_supervised=True)
for image, _ in doggies.shuffle(10).take(1):
    plt.imshow(change_contrast(image, 0.5, 3))
    plt.show()
$ ./_3-main.py
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `3-contrast.py`


---
### 4. Brightness

Write a function `def change_brightness(image, max_delta):` that randomly changes the brightness of an image:

- `image` is a 3D `tf.Tensor` containing the image to change
- `max_delta` is the maximum amount the image should be brightened (or darkened)
- Returns: the altered image

```
$ cat _4-main.py
#!/usr/bin/env python3

import tensorflow as tf
import tensorflow_datasets as tfds
import matplotlib.pyplot as plt
change_brightness = __import__('4-brightness').change_brightness

tf.random.set_seed(4)

doggies = tfds.load('stanford_dogs', split='train', as_supervised=True)
for image, _ in doggies.shuffle(10).take(1):
    plt.imshow(change_brightness(image, 0.3))
    plt.show()
$ ./_4-main.py
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `4-brightness.py`


---
### 5. Hue

Write a function `def change_hue(image, delta):` that changes the hue of an image:

- `image` is a 3D `tf.Tensor` containing the image to change
- `delta` is the amount the hue should change
- Returns: the altered image

```
$ cat _5-main.py
#!/usr/bin/env python3

import tensorflow as tf
import tensorflow_datasets as tfds
import matplotlib.pyplot as plt
change_hue = __import__('5-hue').change_hue

tf.random.set_seed(5)

doggies = tfds.load('stanford_dogs', split='train', as_supervised=True)
for image, _ in doggies.shuffle(10).take(1):
    plt.imshow(change_hue(image, -0.5))
    plt.show()
$ ./_5-main.py
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `5-hue.py`


---
### 6. PCA Color Augmentation (advanced)

Write a function `def pca_color(image, alphas):` that performs PCA color augmentation as described in section 5.1 of the AlexNet paper ("ImageNet Classification with Deep Convolutional Neural Networks", Krizhevsky, Sutskever and Hinton, 2012):

- `image` is a 3D `tf.Tensor` of shape `(height, width, 3)` containing the image to change
- `alphas` is a tuple of length 3 containing the amount that each channel should change (typically drawn once per image from a Gaussian with mean 0 and standard deviation 0.1)
- Scale the three eigenvalues of the RGB covariance by `alphas`, multiply by the matrix of eigenvectors, and add the resulting RGB shift to every pixel
- The repo's solution uses the published ImageNet eigenvalues and eigenvectors rather than computing them from the image
- Returns: the augmented image

```
$ cat __100-main.py
#!/usr/bin/env python3

import tensorflow as tf
import tensorflow_datasets as tfds
import matplotlib.pyplot as plt
import numpy as np
pca_color = __import__('100-pca').pca_color

tf.random.set_seed(100)
np.random.seed(100)

doggies = tfds.load('stanford_dogs', split='train', as_supervised=True)
for image, _ in doggies.shuffle(10).take(1):
    alphas = np.random.normal(0, 0.1, 3)
    plt.imshow(pca_color(image, alphas))
    plt.show()
$ ./__100-main.py
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/data_augmentation`
- File: `100-pca.py`
