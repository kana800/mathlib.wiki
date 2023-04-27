### Representation and Multiplication Of Matrices

I have a lot of questions in my mind but the first is "How am I going to represent the matrix in code?" Lets take the *Identity Matrix* below as an example:

$$
\begin{bmatrix}
1 & 0 & 0\\
0 & 1 & 0\\
0 & 0 & 1\\
\end{bmatrix}
$$
- can I represent them in one array like this, `int arr[matsize] = {1,0,0,0,1,0,0,0,1};`.  The probably here is this a variable length array, `matsize` is not an constant expression (`C90` doesn't  allow *VLA*s but can be used in `C99` ) I can always use *dynamic array allocation* but if i am doing that I need worry about garbage collection...
- what if i represent each *row* in an array or each *col* in an array (*row-major order* or *col-major order*)
```c
[[1,0,0],[0,1,0],[0,0,1]] // rows
[[1,0,0],[0,1,0],[0,0,1]] // cols
```
-  If I am trying this approach I have to deal with lot of arrays;  Represent the matrix in *row* form or *col* form would help me to draw the *row* and *col* pictures of the matrix.
- In `c`, multidimensional arrays are stores in the *row-major order*.<sup>[1]</sup> 

$$
A = \begin{bmatrix}
a_{11} & a_{12} & a_{13}\\
a_{21} & a_{22} & a_{23}\\
a_{31} & a_{32} & a_{33}\\
\end{bmatrix}
$$

- In the above matrix, *row-major order* would be : `a11 a12 a13 a21 a22 a23 a31 a32 a33`
- In the above matrix, *col-major order*  would be:  `a11 a21 a31 a12 a22 a32 a13 a23 a33`
- We will discuss more about this in the next section; when we are talking about *indexing*

> In numpy, the arrays consist of two major components: the raw array data and the information about the raw array data. The raw array data or the data buffer is a *contiguous* block of memory containing fixed-sized data items. <sup>[2]</sup>

Okay, Matrix can be represented a *contiguous* array, The matrix $A$ will be `int* arr = {a11, a12, a13, a21, ... , a33}`;

In our library the matrix library is represented in this structure:
```c
typedef struct __matrix__{
	int* matrix; // pointer to array 
	int size; // size of the matrix
	int rowc; // row count
	int colc; // col count
} matrix;
```

### Multiplication of Matrices

Implementation of Adding and Substracting matrices is pretty much easy; I want to work on *multiplication* first. 

$$
A = \begin{bmatrix}
a_{11} & a_{12} & a_{13}\\
a_{21} & a_{22} & a_{23}\\
a_{31} & a_{32} & a_{33}\\
\end{bmatrix}
\space
B = \begin{bmatrix}
b_{11} & b_{12} & b_{13}\\
b_{21} & b_{22} & b_{23}\\
b_{31} & b_{32} & b_{33}\\
\end{bmatrix}
$$

- The first thing we need to consider is shape of two matrices $A$ and $B$ and whether its *compatible*
- Since all the *matrices* in the library are represented in row-major order we can try to multiple matrix just using row operations
- $AB=C$; The `C` matrix would be :

$$
C=\begin{bmatrix}
c_{11} & c_{12} & c_{13}\\
c_{21} & c_{22} & c_{23}\\
c_{31} & c_{32} & c_{33}\\
\end{bmatrix}
$$

- we know that $c_{11}$ is a sum of the product of row $1$ of $A$ and col $1$ of $B$; The idea of mine is use a sequence to obtain the *indexes* of the elements that is being multiplied
- Like I said before, the matrices in  the library are row-major ordered; To get index of certain element column for example $a_{21}$ it would `3` . 
```
a11 a12 a13 a21 a22 a23 ...
 0   1  2   3   4
```
- For rows the generic sequence would be

$$
\textbf{row}_{ij} = rd(i - 1) + j
$$

- $rd$ stands for row dimension; in a $2 \times 3$ matrix $rd$ would be $2$.
- Example: To get index of element $c_{21}$ in our `arr`; our sequence would be $rd(i-1)+1$

$$
\textbf{row}_{21} = 3(2 - 1) + 1 = 3 + 1 = 4 
$$

- The index if `4`; like mentioned before we need substract $1$; index is $3$.

---

- Example:  Multiply the two matrices $A$ and $B$

$$
A = \begin{bmatrix}
a & b & c\\
d & e & f\\
g & h & i\\
\end{bmatrix}
\space
B = \begin{bmatrix}
j & k\\
l & m\\
n & o\\
\end{bmatrix}
$$

- matrices $A$ and $B$ would be represented in library like this:

```
A -> arr -> a b c d e f g h i
	index-> 0 1 2 3 4 5 6 7 8
	size -> 9
	row  -> 3
	col  -> 3
B -> arr -> j k l m n o
	index-> 0 1 2 3 4 5
	size -> 6
	row  -> 3
	col  -> 2
```

- The answer would look like this :
```
C -> arr -> q r s t u v
	index-> 0 1 2 3 4 5
	size -> 6
	row  -> 3
	col  -> 2
```
- The matrix $C$:

$$
C = \begin{bmatrix}
a & b & c\\
d & e & f\\
g & h & i\\
\end{bmatrix}
\begin{bmatrix}
j & k\\
l & m\\
n & o\\
\end{bmatrix}
= \begin{bmatrix}
q & r\\
s & t\\
u & v\\
\end{bmatrix}
$$

- Each element in the matrix $c$ would be:

```
q = a*j + b*l + c*n
```

---

### References
- [Row and Col Major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order)
- [Internal organization of NumPy arrays](https://numpy.org/devdocs/dev/internals.html)
- [MatLib Doc's](https://github.com/kana800/mathlib)

[1]:https://en.wikipedia.org/wiki/Row-_and_column-major_order
[2]:https://numpy.org/devdocs/dev/internals.html