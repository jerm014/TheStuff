# Project 2326: Advanced Linear Algebra
----

## Resources

**Read or watch**:

* [The determinant | Chapter 6, Essence of linear algebra](https://www.youtube.com/watch?v=Ip3X9LOh2dk)
* [Determinant of a Matrix](https://www.mathsisfun.com/algebra/matrix-determinant.html)
* [Determinant](https://en.wikipedia.org/wiki/Determinant)
* [Laplace expansion](https://en.wikipedia.org/wiki/Laplace_expansion)
* [Minor (linear algebra)](https://en.wikipedia.org/wiki/Minor_(linear_algebra))
* [Inverse of a Matrix using Minors, Cofactors and Adjugate](https://www.mathsisfun.com/algebra/matrix-inverse-minors-cofactors-adjugate.html)
* [Adjugate matrix](https://en.wikipedia.org/wiki/Adjugate_matrix)
* [Inverse matrices, column space and null space | Chapter 7, Essence of linear algebra](https://www.youtube.com/watch?v=uQhTuRlWMxw)
* [Invertible matrix](https://en.wikipedia.org/wiki/Invertible_matrix)
* [Eigenvectors and eigenvalues | Chapter 14, Essence of linear algebra](https://www.youtube.com/watch?v=PFDu9oVAE-g)
* [Eigenvector and Eigenvalue](https://www.mathsisfun.com/algebra/eigenvalue.html)
* [Eigenvalues and eigenvectors](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors)
* [Definite matrix](https://en.wikipedia.org/wiki/Definite_matrix)
* [Sylvester's criterion](https://en.wikipedia.org/wiki/Sylvester%27s_criterion)

**As references**:

* [numpy.linalg.det](https://numpy.org/doc/stable/reference/generated/numpy.linalg.det.html)
* [numpy.linalg.inv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.inv.html)
* [numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html)
* [numpy.linalg.eigvals](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eigvals.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What is a determinant? How would you calculate it?
* What is a minor, cofactor, adjugate? How would you calculate them?
* What is an inverse? How would you calculate it?
* What is a singular matrix, and why does it have no inverse?
* What are eigenvalues and eigenvectors? How would you calculate them?
* What is definiteness of a matrix? How would you determine a matrix's definiteness?
## Requirements

### General

* Allowed editors: `vi`, `vim`, `emacs`
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.9)
* Your files will be executed with `numpy` (version 1.25.2)
* All your files should end with a new line
* The first line of all your files should be exactly `#!/usr/bin/env python3`
* A `README.md` file, at the root of the folder of the project, is mandatory
* Your code should use the `pycodestyle` style (version 2.11.1)
* All your modules should have documentation (`python3 -c 'print(__import__("my_module").__doc__)'`)
* All your classes should have documentation (`python3 -c 'print(__import__("my_module").MyClass.__doc__)'`)
* All your functions (inside and outside a class) should have documentation (`python3 -c 'print(__import__("my_module").my_function.__doc__)'` and `python3 -c 'print(__import__("my_module").MyClass.my_function.__doc__)'`)
* Unless otherwise noted, you are not allowed to import any module
* Tasks 0 to 4 work on matrices given as a `list` of `list`s and must be done without `numpy`; only task 5 may use `import numpy as np`
* All your files must be executable
* The length of your files will be tested using `wc`

## Quiz questions

#### Question #0

What is the determinant of the matrix `[[2, 3], [1, 4]]`?

 * -5

 * 5

 * 8

 * 11

#### Question #1

For the matrix `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`, what is the cofactor `C12` (row 1, column 2, counting from 1)?

 * -6

 * 6

 * -3

 * 3

#### Question #2

The adjugate of a square matrix is:

 * The matrix of its minors

 * The transpose of its cofactor matrix

 * The inverse of its transpose

 * The matrix with every element negated

#### Question #3

A square matrix has an inverse if and only if:

 * Its determinant is 0

 * Its determinant is not 0

 * It is symmetric

 * All of its elements are positive

#### Question #4

Which formula gives the inverse of an invertible square matrix `A`?

 * `adj(A) * det(A)`

 * `adj(A) / det(A)`

 * `cofactor(A) / det(A)`

 * `minor(A) / det(A)`

#### Question #5

If `A` is a 3x3 matrix with `det(A) = 2`, what is `det(2A)`?

 * 4

 * 6

 * 8

 * 16

#### Question #6

The symmetric matrix `[[1, 1], [1, 1]]` has eigenvalues 0 and 2. What is its definiteness?

 * Positive definite

 * Positive semi-definite

 * Negative semi-definite

 * Indefinite

#### Question #7

A symmetric matrix with one positive and one negative eigenvalue is:

 * Positive definite

 * Negative definite

 * Negative semi-definite

 * Indefinite

----
## Tasks
---
### 0. Determinant

Write a function `def determinant(matrix):` that calculates the determinant of a matrix:

- `matrix` is a list of lists whose determinant should be calculated
- If `matrix` is not a list of lists, raise a `TypeError` with the message `matrix must be a list of lists`
- If `matrix` is not square, raise a `ValueError` with the message `matrix must be a square matrix`
- The list `[[]]` represents a `0x0` matrix
- Returns: the determinant of `matrix`

```
$ cat 0-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    determinant = __import__('0-determinant').determinant

    mat0 = [[]]
    mat1 = [[5]]
    mat2 = [[1, 2], [3, 4]]
    mat3 = [[1, 1], [1, 1]]
    mat4 = [[5, 7, 9], [3, 1, 8], [6, 2, 4]]
    mat5 = []
    mat6 = [[1, 2, 3], [4, 5, 6]]

    print(determinant(mat0))
    print(determinant(mat1))
    print(determinant(mat2))
    print(determinant(mat3))
    print(determinant(mat4))
    try:
        determinant(mat5)
    except Exception as e:
        print(e)
    try:
        determinant(mat6)
    except Exception as e:
        print(e)
$ ./0-main.py
1
5
-2
0
192
matrix must be a non-empty square matrix
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/advanced_linear_algebra`
- File: `0-determinant.py`

---
### 1. Minor

Write a function `def minor(matrix):` that calculates the minor matrix of a matrix:

- `matrix` is a list of lists whose minor matrix should be calculated
- If `matrix` is not a list of lists, raise a `TypeError` with the message `matrix must be a list of lists`
- If `matrix` is not square or is empty, raise a `ValueError` with the message `matrix must be a non-empty square matrix`
- Returns: the minor matrix of `matrix`

```
$ cat 1-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    minor = __import__('1-minor').minor

    mat1 = [[5]]
    mat2 = [[1, 2], [3, 4]]
    mat3 = [[1, 1], [1, 1]]
    mat4 = [[5, 7, 9], [3, 1, 8], [6, 2, 4]]
    mat5 = []
    mat6 = [[1, 2, 3], [4, 5, 6]]

    print(minor(mat1))
    print(minor(mat2))
    print(minor(mat3))
    print(minor(mat4))
    try:
        minor(mat5)
    except Exception as e:
        print(e)
    try:
        minor(mat6)
    except Exception as e:
        print(e)
$ ./1-main.py
[[1]]
[[4, 3], [2, 1]]
[[1, 1], [1, 1]]
[[-12, -36, 0], [10, -34, -32], [47, 13, -16]]
matrix must be a non-empty square matrix
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/advanced_linear_algebra`
- File: `1-minor.py`

---
### 2. Cofactor

Write a function `def cofactor(matrix):` that calculates the cofactor matrix of a matrix:

- `matrix` is a list of lists whose cofactor matrix should be calculated
- If `matrix` is not a list of lists, raise a `TypeError` with the message `matrix must be a list of lists`
- If `matrix` is not square or is empty, raise a `ValueError` with the message `matrix must be a non-empty square matrix`
- Returns: the cofactor matrix of `matrix`

```
$ cat 2-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    cofactor = __import__('2-cofactor').cofactor

    mat1 = [[5]]
    mat2 = [[1, 2], [3, 4]]
    mat3 = [[1, 1], [1, 1]]
    mat4 = [[5, 7, 9], [3, 1, 8], [6, 2, 4]]
    mat5 = []
    mat6 = [[1, 2, 3], [4, 5, 6]]

    print(cofactor(mat1))
    print(cofactor(mat2))
    print(cofactor(mat3))
    print(cofactor(mat4))
    try:
        cofactor(mat5)
    except Exception as e:
        print(e)
    try:
        cofactor(mat6)
    except Exception as e:
        print(e)
$ ./2-main.py
[[1]]
[[4, -3], [-2, 1]]
[[1, -1], [-1, 1]]
[[-12, 36, 0], [-10, -34, 32], [47, -13, -16]]
matrix must be a non-empty square matrix
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/advanced_linear_algebra`
- File: `2-cofactor.py`

---
### 3. Adjugate

Write a function `def adjugate(matrix):` that calculates the adjugate matrix of a matrix:

- `matrix` is a list of lists whose adjugate matrix should be calculated
- If `matrix` is not a list of lists, raise a `TypeError` with the message `matrix must be a list of lists`
- If `matrix` is not square or is empty, raise a `ValueError` with the message `matrix must be a non-empty square matrix`
- Returns: the adjugate matrix of `matrix`

```
$ cat 3-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    adjugate = __import__('3-adjugate').adjugate

    mat1 = [[5]]
    mat2 = [[1, 2], [3, 4]]
    mat3 = [[1, 1], [1, 1]]
    mat4 = [[5, 7, 9], [3, 1, 8], [6, 2, 4]]
    mat5 = []
    mat6 = [[1, 2, 3], [4, 5, 6]]

    print(adjugate(mat1))
    print(adjugate(mat2))
    print(adjugate(mat3))
    print(adjugate(mat4))
    try:
        adjugate(mat5)
    except Exception as e:
        print(e)
    try:
        adjugate(mat6)
    except Exception as e:
        print(e)
$ ./3-main.py
[[1]]
[[4, -2], [-3, 1]]
[[1, -1], [-1, 1]]
[[-12, -10, 47], [36, -34, -13], [0, 32, -16]]
matrix must be a non-empty square matrix
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/advanced_linear_algebra`
- File: `3-adjugate.py`

---
### 4. Inverse

Write a function `def inverse(matrix):` that calculates the inverse of a matrix:

- `matrix` is a list of lists whose inverse should be calculated
- If `matrix` is not a list of lists, raise a `TypeError` with the message `matrix must be a list of lists`
- If `matrix` is not square or is empty, raise a `ValueError` with the message `matrix must be a non-empty square matrix`
- Returns: the inverse of `matrix`, or `None` if `matrix` is singular

```
$ cat 4-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    inverse = __import__('4-inverse').inverse

    mat1 = [[5]]
    mat2 = [[1, 2], [3, 4]]
    mat3 = [[1, 1], [1, 1]]
    mat4 = [[5, 7, 9], [3, 1, 8], [6, 2, 4]]
    mat5 = []
    mat6 = [[1, 2, 3], [4, 5, 6]]

    print(inverse(mat1))
    print(inverse(mat2))
    print(inverse(mat3))
    print(inverse(mat4))
    try:
        inverse(mat5)
    except Exception as e:
        print(e)
    try:
        inverse(mat6)
    except Exception as e:
        print(e)
$ ./4-main.py
[[0.2]]
[[-2.0, 1.0], [1.5, -0.5]]
None
[[-0.0625, -0.052083333333333336, 0.24479166666666666], [0.1875, -0.17708333333333334, -0.06770833333333333], [0.0, 0.16666666666666666, -0.08333333333333333]]
matrix must be a non-empty square matrix
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/advanced_linear_algebra`
- File: `4-inverse.py`

---
### 5. Definiteness

Write a function `def definiteness(matrix):` that calculates the definiteness of a matrix:

- `matrix` is a `numpy.ndarray` of shape `(n, n)` whose definiteness should be calculated
- If `matrix` is not a `numpy.ndarray`, raise a `TypeError` with the message `matrix must be a numpy.ndarray`
- If `matrix` is not a valid matrix, return `None`
- Return: the string `Positive definite`, `Positive semi-definite`, `Negative semi-definite`, `Negative definite`, or `Indefinite` if the matrix is positive definite, positive semi-definite, negative semi-definite, negative definite or indefinite, respectively
- If `matrix` does not fit any of the above categories, return `None`
- You may `import numpy as np`

```
$ cat 5-main.py
#!/usr/bin/env python3

if __name__ == '__main__':
    definiteness = __import__('5-definiteness').definiteness
    import numpy as np

    mat1 = np.array([[5, 1], [1, 1]])
    mat2 = np.array([[2, 4], [4, 8]])
    mat3 = np.array([[-1, 1], [1, -1]])
    mat4 = np.array([[-2, 4], [4, -9]])
    mat5 = np.array([[1, 2], [2, 1]])
    mat6 = np.array([])
    mat7 = np.array([[1, 2, 3], [4, 5, 6]])
    mat8 = [[1, 2], [1, 2]]

    print(definiteness(mat1))
    print(definiteness(mat2))
    print(definiteness(mat3))
    print(definiteness(mat4))
    print(definiteness(mat5))
    print(definiteness(mat6))
    print(definiteness(mat7))
    try:
        definiteness(mat8)
    except Exception as e:
        print(e)
$ ./5-main.py
Positive definite
Positive semi-definite
Negative semi-definite
Negative definite
Indefinite
None
None
matrix must be a numpy.ndarray
$
```

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `math/advanced_linear_algebra`
- File: `5-definiteness.py`
