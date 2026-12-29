
---

# 🌟 **1. Dos formas de escribir la serie de Fourier**

## **Forma trigonométrica (la clásica)**
La que ya conoces:

$$
f(x)=\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(a_n\cos(nx)+b_n\sin(nx)\right)
$$

Aquí aparecen **$a_n$** y **$b_n$**.

---

## **Forma compleja**
Usando exponentiales complejas:

$$
f(x)=\sum_{n=-\infty}^{\infty} c_n e^{inx}
$$

Aquí aparecen **$c_n$**.

---

# 🌟 **2. ¿Qué es $c_n$?**

**Definición:**

$$
c_n = \frac{1}{2\pi}\int_{-\pi}^{\pi} f(x)e^{-inx}\,dx
$$

Es decir, **es el coeficiente de Fourier en la base ortonormal $\{e^{inx}\}$**.

---

# 🌟 **3. ¿Cómo se relacionan $c_n$ con $a_n$ y $b_n$?**

Usamos las identidades:

$$
\cos(nx)=\frac{e^{inx}+e^{-inx}}{2},\qquad
\sin(nx)=\frac{e^{inx}-e^{-inx}}{2i}
$$

Si sustituyes estas en la serie trigonométrica, obtienes:

$$
c_n = \frac{1}{2}(a_n - ib_n),\qquad n\ge 1
$$

$$
c_{-n} = \frac{1}{2}(a_n + ib_n)
$$

Y para $n=0$:

$$
c_0 = \frac{a_0}{2}
$$

---

# 🌟 **4. ¿Entonces qué depende de qué?**

- **$a_n$ y $b_n$** dependen de integrales con cosenos y senos.  
- **$c_n$** depende de una sola integral con $e^{-inx}$.  
- **Pero matemáticamente contienen la MISMA información.**

La forma compleja es solo una **reexpresión más compacta**.

---

# 🌟 **5. ¿Por qué usar $c_n$?**

Porque:

- simplifica demostraciones  
- hace más fácil trabajar con convoluciones  
- conecta directamente con la transformada de Fourier  
- convierte trigonometría en álgebra lineal compleja  
- la base $\{e^{inx}\}$ es ortonormal en $L^2([-\pi,\pi])$

En análisis moderno, **la forma compleja es la estándar**.

---

# 🌟 **6. Ejemplo rápido**

Sea $f(x)=x$ en $[-\pi,\pi]$.

Ya sabemos que:

$$
a_n = 0,\qquad b_n = -\frac{2(-1)^n}{n}
$$

Entonces:

$$
c_n = \frac{1}{2}(0 - i b_n) = \frac{i}{2}\frac{2(-1)^n}{n} = i\frac{(-1)^n}{n}
$$

$$
c_{-n} = -i\frac{(-1)^n}{n}
$$

Y la serie compleja queda:

$$
x = \sum_{n\neq 0} i\frac{(-1)^n}{n} e^{inx}
$$

Hermosa y compacta.

---

# 🎯 **Conclusión**

Sí homs, $c_n$ es simplemente el coeficiente de Fourier en la **base compleja**.  
No es un coeficiente nuevo:  
**contiene exactamente la misma información que $a_n$ y $b_n$, solo que empaquetada de forma más elegante.**

---

