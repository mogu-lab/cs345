# Skills Check

This course assumes knowledge of the topics and skills listed below, in addition to everything you learned in CS 245. Although you may not have experience with every single one of these, we expect that by satisfying the prerequisites, you can self-learn whatever you're missing prior to the start of the course. **Please make time to go through all of the topics and tutorials below.**


## Coding

**Object-Oriented Programming in Python.** In the homework, you'll implement probabilistic models and inference algorithms as Python classes. Before the course starts, you should be comfortable with:
* Writing a class with a constructor (`__init__`), attributes (`self.x`), and methods.
* Creating instances of a class, and calling their methods.
* Using inheritance to extend a class: overriding its methods, and calling the original ones using `super()`.

To learn or review these, we recommend:
* Reading [this tutorial](https://realpython.com/python3-object-oriented-programming/), which covers all of the above.
* If you prefer videos, watching [this one on classes and instances](https://youtu.be/ZDa-Z5JzLYM), and then the one on inheritance from the same series (Tutorial 4).

To check your understanding, write a class, `Rectangle`, that has a method for computing its area. Then, write a class, `Square`, that inherits from `Rectangle`, and whose constructor takes in only one number.


## Math

**Matrix Multiplication.** We will use matrices to write down our models, and to make our code fast. If $A$ is an $N \times K$ matrix and $B$ is a $K \times M$ matrix, then their product, $A B$, is an $N \times M$ matrix, with entries:
\begin{align*}
(A B)_{n, m} &= \sum\limits_{k=1}^K A_{n, k} \cdot B_{k, m}
\end{align*}
Before the course starts, you should be able to multiply two small matrices by hand, and to tell from the shapes of two matrices whether they can be multiplied, and what the shape of their product is. To learn or review these, we recommend:
* Reading [this tutorial](https://www.mathsisfun.com/algebra/matrix-multiplying.html), which walks you through the computation step by step.
* Watching [this video](https://www.3blue1brown.com/lessons/matrix-multiplication) for intuition about what matrix multiplication means geometrically.
* Reviewing how we used matrices in the CS 245 chapter on [neural networks](https://mogu-lab.github.io/probabilistic-foundations-of-ml/neural-networks#efficient-representations-via-matrices).

To check your understanding, compute the following by hand. Then, swap the order of the two matrices. What's the shape of the product now?
\begin{align*}
\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 0 \\ 0 & 4 \end{bmatrix}
\end{align*}
