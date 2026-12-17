# Lectura básica: Integración por partes (5 minutos)

## ¿Para qué sirve?
Para integrar un **producto** de dos funciones cuando la sustitución no alcanza.
Ejemplos: `x·eˣ`, `x²·ln x`, `ln x`.

## La fórmula (aprenderla de memoria)

```
∫ u dv = u·v − ∫ v du
```

Frase para recordarla: **"u por v, menos la integral de v por du"**.

## Los 4 pasos
1. Escoger `u` y `dv`.
2. Derivar `u` para sacar `du`.
3. Integrar `dv` para sacar `v`.
4. Reemplazar en la fórmula y resolver la integral que quede (debe ser más fácil que la original).

## ¿Cuál es u? Regla LIATE
Escoge como `u` lo que aparezca **primero** en esta lista:

| Letra | Tipo | Ejemplo |
|---|---|---|
| **L** | Logaritmo | ln x |
| **I** | Inversa trigonométrica | arctan x |
| **A** | Algebraica (polinomio) | x, x², 3x+1 |
| **T** | Trigonométrica | sen x, cos x |
| **E** | Exponencial | eˣ, e^(2x) |

Todo lo demás es `dv`.

## Ejemplo 1 (el más básico): ∫ x eˣ dx
- `u = x` → `du = dx`
- `dv = eˣ dx` → `v = eˣ`

```
∫ x eˣ dx = x·eˣ − ∫ eˣ dx = x·eˣ − eˣ + C = eˣ(x − 1) + C
```

## Ejemplo 2 (con logaritmo): ∫ ln x dx
- `u = ln x` → `du = dx/x`
- `dv = dx` → `v = x`

```
∫ ln x dx = x·ln x − ∫ x·(dx/x) = x·ln x − x + C = x(ln x − 1) + C
```

Este es el de clase: ∫₂³ ln x dx = [x(ln x − 1)] de 2 a 3 = **0,909**.

## Ejemplo 3: ∫ x² ln x dx
- `u = ln x` → `du = dx/x`
- `dv = x² dx` → `v = x³/3`

```
= (x³/3)·ln x − ∫ (x³/3)(1/x) dx
= (x³/3)·ln x − (1/3)∫ x² dx
= (x³/3)·ln x − x³/9 + C
```

## Reglas de la foto (repasar)
- `∫ dx/x = ln|x| + C`
- `∫ dx/(ax ± b) = (1/a)·ln|ax ± b| + C`
- `∫ eˣ dx = eˣ + C`
- `∫ e^(ax±b) dx = (1/a)·e^(ax±b) + C`

## Errores comunes
- Olvidar el signo **menos** antes de la segunda integral.
- Olvidar el `1/a` al integrar `e^(ax+b)`.
- Escoger `u = eˣ` y `dv = x dx`: la integral queda más difícil, no más fácil. Si pasa, cambia la elección.
- En definidas, evaluar `u·v` **y** la segunda integral en los límites.

## Para leer en el libro
*Matemáticas para administración y economía*, Sección 15.1, págs. 686–688.
Después, los ejercicios están en `PLAN_ESTUDIO_INTEGRACION_POR_PARTES.md`.
