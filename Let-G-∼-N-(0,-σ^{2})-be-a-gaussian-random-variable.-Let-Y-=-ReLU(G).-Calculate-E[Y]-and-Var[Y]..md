### Problem 
Let $G ∼ N (0, σ^{2})$ be a Gaussian random variable. Let $Y = ReLU(G)$. Calculate $E[Y]$ and $Var[Y]$.


### Solution:

Let $G \sim \mathcal{N}(0,\sigma^2)$ be a Gaussian random variable, and let $Y = \text{ReLU}(G) = \max(0,G)$ be the output of the rectified linear unit applied to $G$.

To calculate the expected value of $Y$, we can use the definition of the ReLU function:

\begin{align*}
E[Y] &= E[\max(0,G)] \\

&= \int_{-\infty}^0 0 \cdot \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{g^2}{2\sigma^2}} dg + \int_0^\infty g \cdot \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{g^2}{2\sigma^2}} dg \\

&= \frac{1}{\sqrt{2\pi}\sigma} \int_0^\infty g e^{-\frac{g^2}{2\sigma^2}} dg \\
\end{align*}


To solve this integral, we can use a substitution. Let's set:

$$u = \frac{g^{2}}{2\sigma^{2}}$$

Then we have:

$$du = \frac{g}{\sigma^{2}} dg$$

Solving for $g$, we get:

$$g = \sigma \sqrt{2u}$$

Substituting this into our original integral, we get:

$$\int_{0}^{\infty} g e^{-\frac{g{2}}{2\sigma^{2}}} dg = \int_{0}^{\infty} \sigma \sqrt{2u} e^{-u} \frac{\sigma^{2}}{\sqrt{2u}} du $$

Simplifying, we get:

$$\int_{0}^{\infty} \sigma^{2} e^{-u} du$$

This is just the integral of the exponential function with limits of integration from 0 to infinity, which is equal to 1. Therefore, we have:

$$\int_{0}^{\infty} x e^{-\frac{x^{2}}{2\sigma^{2}}} dx$ = $\sigma^{2}$$

So the value of the integral is simply $\sigma^{2}$

\begin{align*}
E[Y] &= \frac{1}{\sqrt{2\pi}\sigma} \sigma^{2}\\
E[Y] &= \frac{\sigma}{\sqrt{2\pi}}
\end{align*}

where we made the substitution $u = g/\sigma$ in the integral.

To calculate the variance of $Y$, we can use the formula for the variance of a truncated normal distribution:

\begin{align*}
\text{Var}[Y] &= E[G^2 | G > 0] - E[G | G > 0]^2 \\

&= \int_0^\infty g^2 \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{g^2}{2\sigma^2}} dg - \left(\int_0^\infty g \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{g^2}{2\sigma^2}} dg\right)^2 \\

&= \frac{1}{\sqrt{2\pi}\sigma} \int_0^\infty g^2 e^{-\frac{g^2}{2\sigma^2}} dg - \frac{1}{2\pi\sigma^2} \left(\int_0^\infty g e^{-\frac{g^2}{2\sigma^2}} dg\right)^2 \\
\end{align*}



To solve this integral, we can use integration by parts. Let's set:

$u = x$

$dv = x e^{-\frac{x^{2}}{2\sigma^{2}}} dx$

Then we have:

$du = dx$

$v = -\sigma^{2} e^{-\frac{x^{2}}{2\sigma^{2}}}$

Using the formula for integration by parts, we get:

$\int_{0}^{\infty} x^{2} e^{-\frac{x^{2}}{2\sigma^{2}}} dx = \left[ -x\sigma^{2} e^{-\frac{x^{2}}{2\sigma^{2}}} \right]{0}^{\infty} + \int{0}^{\infty} \sigma^{2} e^{-\frac{x^{2}}{2\sigma^{2}}} dx$

The first term evaluates to zero, since $e^{-\frac{x^{2}}{2\sigma^{2}}}$ goes to zero faster than $x$ as $x$ approaches infinity.

The second term is just the integral we solved in the previous question, which is equal to $\sigma^{2}$.

Therefore, we have:

$\int_{0}^{\infty} x^{2} e^{-\frac{x^{2}}{2\sigma^{2}}} dx = \frac{\sigma^{3}\sqrt{\pi}}{\sqrt{2}}$

So the value of the integral is $\frac{\sigma^{3}\sqrt{\pi}}{\sqrt{2}}$.


\begin{align*}
\frac{1}{\sqrt{2\pi}\sigma} \int_{0}^{\infty} x^{2} e^{-\frac{x^{2}}{2\sigma^{2}}} dx &= \frac{1}{\sqrt{2\pi}\sigma} \frac{\sigma^{3}\sqrt{\pi}}{\sqrt{2}}\\

&= \frac{\sigma^{2}}{2}
\end{align*}





\begin{align*}
\text{Var}[Y] &= \frac{\sigma^{2}}{2} - \frac{\sigma^2}{2\pi} \left(\int_0^\infty u e^{-\frac{u^2}{2}} du\right)^2 \\
&= \frac{\sigma^{2}}{2} - \frac{\sigma^{2}}{2\pi} \\

&= \frac{\sigma^{2}(\pi - 1)}{2\pi}
\end{align*}

where we made the substitution $u = g/\sigma$ in the integrals.

Therefore, we have $E[Y] = \frac{\sigma}{\sqrt{2\pi}}$ and $\text{variance}[Y] = \frac{\sigma^{2}(\pi - 1)}{2\pi}$.

This means that as the variance of $G$ increases, the expected value of $Y$ remains the same, but the variance of $Y$ increases proportionally. 

This makes intuitive sense, since as the variance of $G$ increases, the output of the ReLU function becomes more spread out and therefore has a higher variance.

However, we assumes that $\sigma > 0$, since otherwise $Y = 0$ almost surely.