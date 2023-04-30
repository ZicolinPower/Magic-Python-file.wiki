# Exercise 
Consider two neurons $f(x) = ReLU(w^{T}x + b)$ and $g(x) = S(w^{T}x + b)$. Let $x ∈ \mathbb{R}^{d}$ and $0 ≤ y ≤ 1$.
Let $C_{sq}(y, \bar{y}) = (y − \bar{y})^{2}$ and $C_{cross}(y, \bar{y}) = \bar{y}ln (y) + (1 − \bar{y})ln(1 − y)$ be respectively the square loss and cross-entropy loss.

Calculate the four expressions:

a) $\frac{\partial}{\partial_{wi}} C_{sq}(g(x), \bar{y})$.

b) $\frac{\partial}{\partial_{wi}} C_{cross}(g(x), \bar{y})$.

c) $\frac{\partial}{\partial_{wi}} C_{sq}(f(x), \bar{y})$.

d) Would there be a problem computing the gradient of cross-entropy loss for the ReLU neuron?

# Solution

### Question a:

Given that, 
$$f(x) = ReLU(w^{T}x + b)$$

$$and$$ 

$$g(x) = S(w^{T}x + b)$$

Then,

\begin{align*}
g^{'}(x)&=g(x)(1-g(x))\\
f^{'}(x)&=\begin{cases} 1 \ \ x  \geq 0 \\
0 \ \ x < 0 
\end{cases}
\end{align*}

So that,
\begin{align*}
\frac{\partial }{\partial w_i}C_{sq}(g(x),\bar{y})&=\frac{\partial C_{sq}}{\partial g(x)} \times\frac{\partial g(x)}{\partial w_i}  \\
\frac{\partial C_{sq}}{\partial g(x)}&=\frac{\partial}{\partial g(x)} (g(x)- \bar{x})^2 \\
&= 2(g(x)- \bar{y}) \\

\frac{\partial g(x)}{\partial w_i} &= g^{'}(x)=g(x)(1-g(x))\\

\frac{\partial }{\partial w_i}C_{sq}(g(x),\bar{y})&=2(g(x)- \bar{y})g(x)(1-g(x))\\
\end{align*}


### Question b:

\begin{align*}
\frac{\partial }{\partial w_i}C_{cross}(g(x),\bar{y})&= \frac{\partial C_{cross}}{\partial g(x)} \times \frac{\partial g(x)}{\partial w_i}  \\

\frac{\partial C_{cross}}{\partial g(x)} &=\frac{\partial}{\partial g(x)} \left\lbrace \bar{y} ln(g(x))+(1-\bar{y}ln(1-g(x)))\right\rbrace  \\
&= \frac{\bar{y}}{ln(g)}-\frac{(1-\bar{y})}{ln(1-g)} \\

\frac{\partial g(x)}{\partial w_i} &= g^{'}(x)= g(x)(1-g(x))\\

\frac{\partial }{\partial w_i}C_{cross}(g(x),\bar{y})&=(\frac{\bar{y}}{ln(g)}-\frac{(1-\bar{y})}{ln(1-g)})g(1-g)\\
\end{align*}


### Question c:

\begin{align*}
\frac{\partial }{\partial w_i}C_{sq}(f(x),\bar{y})&=\frac{\partial C_{sq}}{\partial f(x)} \times \frac{\partial f(x)}{\partial w_i}  \\
\frac{\partial C_{sq}}{\partial f(x)}&=\frac{\partial}{\partial f(x)} (f(x)- \bar{x})^2 \\
 &= 2(f(x)- \bar{y}) \\
\frac{\partial f(x)}{\partial w_i} &= f^{'}(x)=\begin{cases} 1 \ \ w^T \cdot x +b  \geq 0 \\ 0 \ \ w^T \cdot x +b < 0 
\end{cases}\\
\frac{\partial }{\partial w_i}C_{sq}(f(x),\bar{y})&=\begin{cases} 2(f(x)- \bar{y}) & w^T \cdot x +b  \geq 0 \\
0 & w^T \cdot x +b < 0 
\end{cases}\\
\end{align*}


### Question d:

\begin{align*}
\frac{\partial }{\partial w_i}C_{cross}(f(x),\bar{y})&=
\frac{\partial C_{cross}}{\partial f(x)} \times
\frac{\partial f(x)}{\partial w_i}  \\
\frac{\partial C_{cross}}{\partial f(x)} &=
\frac{\partial}{\partial f(x)} \left\lbrace \bar{y} ln(f(x))+(1-\bar{y}ln(1-f(x)))\right\rbrace  \\
&= \frac{\bar{y}}{f}-\frac{1-\bar{y}}{1-f} \\
\frac{\partial f(x)}{\partial w_i} &= f^{'}(w^T \cdot x +b )=\begin{cases} x_i \ \ w^T \cdot x +b  \geq 0 \\
0 \ \ w^T \cdot x +b < 0 
\end{cases}\\
\frac{\partial }{\partial w_i}C_{cross}(f(x),\bar{y})&=\begin{cases} x_i \frac{\bar{y}}{f}-x_i \frac{(1-\bar{y})}{1-f}
 & w^T \cdot x +b  \geq 0 \\
0 & w^T \cdot x +b < 0 
\end{cases}\\
\end{align*}

Most definitely, there would be a problem, If there exist,

$$f(w^T \cdot x +b)=0$$ $$or$$ $$f(w^T \cdot x +b)=1.$$ 

The gradient is not defined on these two points.