# Skills Check

This course assumes knowledge of the topics and skills listed below, in addition to everything you learned in CS 245. Although you may not have experience with every single one of these, we expect that by satisfying the prerequisites, you can self-learn whatever you're missing prior to the start of the course. **Please make time to go through all of the topics and tutorials below.**

## Coding

**Object-Oriented Programming in Python.** In the homework, you'll implement probabilistic models and inference algorithms as Python classes. Before the course starts, you should be comfortable with:

- Writing a class with a constructor (`__init__`), attributes (`self.x`), and methods.
- Creating instances of a class, and calling their methods.
- Using inheritance to extend a class: overriding its methods, and calling the original ones using `super()`.

To learn or review these, we recommend:

- Reading [this tutorial](https://realpython.com/python3-object-oriented-programming/), which covers all of the above.
- If you prefer videos, watching [this one on classes and instances](https://youtu.be/ZDa-Z5JzLYM), and then the one on inheritance from the same series (Tutorial 4).

To check your understanding, write a class, `Rectangle`, that has a method for computing its area. Then, write a class, `Square`, that inherits from `Rectangle`, and whose constructor takes in only one number.

## Math

**Matrix Multiplication.** We will use matrices to write down our models, and to make our code fast. If $A$ is an $N \times K$ matrix and $B$ is a $K \times M$ matrix, then their product, $A B$, is an $N \times M$ matrix, with entries:

$$
\begin{aligned}
(A B)_{n, m} &= \sum\limits_{k=1}^K A_{n, k} \cdot B_{k, m}
\end{aligned}
$$

Before the course starts, you should be able to multiply two small matrices by hand, and to tell from the shapes of two matrices whether they can be multiplied, and what the shape of their product is. To learn or review these, we recommend:

- Reading [this tutorial](https://www.mathsisfun.com/algebra/matrix-multiplying.html), which walks you through the computation step by step.
- Watching [this video](https://www.3blue1brown.com/lessons/matrix-multiplication) for intuition about what matrix multiplication means geometrically.
- Reviewing how we used matrices in the CS 245 chapter on [neural networks](https://mogu-lab.github.io/probabilistic-foundations-of-ml/neural-networks#efficient-representations-via-matrices).

**Matrix Transposition.** The transpose of a matrix, $A^\intercal$, swaps its rows and columns. That is, if $A$ is an $N \times K$ matrix, then $A^\intercal$ is a $K \times N$ matrix, with entries $(A^\intercal)_{k, n} = A_{n, k}$. You should be able to transpose a small matrix by hand, and know that transposing a product reverses its order:

$$
\begin{aligned}
(A B)^\intercal &= B^\intercal A^\intercal
\end{aligned}
$$

To learn or review this, we recommend reading [this tutorial](https://mathigon.org/course/linear-algebra/transposes).

**Matrix Inverses.** You can think of the inverse of a matrix, $A^{-1}$, as the matrix version of $\frac{1}{a}$. Just like $a \cdot \frac{1}{a} = 1$, multiplying a matrix by its inverse gives us the identity matrix, $I$ (which has 1s along its diagonal and 0s everywhere else):

$$
\begin{aligned}
A A^{-1} &= A^{-1} A = I
\end{aligned}
$$

Only square matrices can have an inverse, and not all of them do. We will *not* ask you to compute inverses by hand---you only need to know the property above. To learn or review this, we recommend reading [this tutorial](https://www.mathsisfun.com/algebra/matrix-inverse.html) (you can skip the parts about how to calculate the inverse).
