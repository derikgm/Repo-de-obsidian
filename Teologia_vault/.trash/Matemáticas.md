¡Perfecto! Vamos a hacer un ejercicio completo de graficación usando primera y segunda derivada con una función que tenga asíntota vertical y sea racional simple.

---

Función propuesta

f(x) = \frac{x}{x - 3}

---

1. Dominio y asíntotas

Dominio:
Denominador x - 3 = 0 \Rightarrow x = 3 → \mathbb{R} \setminus \{3\}

Asíntota vertical:

\lim_{x \to 3^+} \frac{x}{x - 3} = +\infty, \quad \lim_{x \to 3^-} \frac{x}{x - 3} = -\infty

A.V. en x = 3.

Asíntota horizontal:

\lim_{x \to \pm\infty} \frac{x}{x - 3} = 1

A.H. en y = 1.

---

2. Intersecciones con ejes

· Eje Y (x = 0): f(0) = \frac{0}{-3} = 0 → Punto (0,0)
· Eje X (y = 0): numerador x = 0 → mismo punto (0,0)

---

3. Primera derivada (crecimiento, decrecimiento, extremos)

f'(x) = \frac{1\cdot(x-3) - x\cdot 1}{(x-3)^2} = \frac{x-3 - x}{(x-3)^2} = \frac{-3}{(x-3)^2}

· f'(x) < 0 para todo x \neq 3 (denominador siempre positivo, numerador -3 negativo).
· La función es decreciente en (-\infty,3) y en (3,\infty).
· No hay puntos críticos (derivada nunca cero).

---

4. Segunda derivada (concavidad, puntos de inflexión)

Derivamos f'(x) = -3(x-3)^{-2}:

f''(x) = -3 \cdot (-2)(x-3)^{-3} = \frac{6}{(x-3)^3}

· Signo de f''(x) depende del denominador:
  · Si x > 3: (x-3)^3 > 0 → f''(x) > 0 → Cóncava hacia arriba en (3,\infty)
  · Si x < 3: (x-3)^3 < 0 → f''(x) < 0 → Cóncava hacia abajo en (-\infty,3)
· No hay puntos de inflexión en el dominio (cambia concavidad en x=3, pero no está en el dominio).

---

5. Resumen del comportamiento

· Rama izquierda (x<3): decreciente, cóncava hacia abajo, viene de y=1 por arriba (cuando x\to -\infty), cae hacia -\infty al acercarse a x=3^-. Pasa por (0,0).
· Rama derecha (x>3): decreciente, cóncava hacia arriba, viene de +\infty (cuando x\to 3^+) y desciende acercándose a y=1 por arriba cuando x\to +\infty.

---

6. Gráfica mental

7. Dibuja A.V. en x=3 (línea vertical punteada).
8. Dibuja A.H. en y=1 (línea horizontal punteada).
9. Izquierda de x=3: curva arriba de y=1 inicialmente, bajando, pasa por (0,0), luego cae abruptamente a -\infty cerca de x=3^-.
10. Derecha de x=3: curva comienza en +\infty cerca de x=3^+, baja y se acerca a y=1 desde arriba.
11. No hay máximos ni mínimos locales.

---

¿Quieres que profundice en algún paso o prefiere otra función con asíntota oblicua en lugar de horizontal para aplicar también derivadas?