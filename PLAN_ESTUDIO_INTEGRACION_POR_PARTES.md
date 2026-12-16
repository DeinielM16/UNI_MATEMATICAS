# Plan de estudio: Integración por partes (Sección 15.1)

Libro: *Matemáticas para administración y economía* (Haeussler), Cap. 15, Sección 15.1, páginas 686–688.
Ejercicios: **Problemas 15.1, pág. 688** (PDF del libro: páginas 710–712).

---

## 1. Lo que vimos hoy (16/12/2026)

**Fórmula:** `∫ u dv = u·v − ∫ v du`

**Regla:** se escoge `u` (se deriva) y `dv` (se integra). Se usa cuando la integral no se resuelve sólo por sustitución.

Ejemplos hechos en clase (de tu cuaderno):

| Integral | u | dv | Resultado |
|---|---|---|---|
| ∫ y³ ln y dy | ln y | y³ dy | (y⁴/4) ln y − y⁴/16 + C |
| ∫ x e^(2x−1) dx | x | e^(2x−1) dx | ½ x e^(2x−1) − ¼ e^(2x−1) + C |
| ∫₂³ ln x dx (Ej. 15.1) | ln x | dx | x(ln x − 1) → **0,909** |
| ∫ 12x/√(1+4x) dx | 12x | (1+4x)^(−1/2) dx | 6x(1+4x)^(1/2) − (1+4x)^(3/2) + C |

Trucos que salieron en clase:
- Para hallar `v` a veces hace falta **sustitución dentro** de la integración por partes (z = 1+4x, o 2x−1).
- En integrales definidas: calcular la primitiva y evaluar en los límites (3 y 2).
- Si en la 2.ª integral sale constante×algo simple, se saca la constante afuera.

## 2. Reglas básicas de la foto (IMG_4449) — memorizar

| Integral | Resultado |
|---|---|
| ∫ dx/x | ln\|x\| + C |
| ∫ dx/(x ± a) | ln\|x ± a\| + C |
| ∫ dx/(ax ± b) | (1/a) ln\|ax ± b\| + C |
| ∫ eˣ dx | eˣ + C |
| ∫ e^(x±a) dx | e^(x±a) + C |
| ∫ e^(ax±b) dx | (1/a) e^(ax±b) + C |

(En la foto la tercera fila a la izquierda está tapada por el profesor; la fórmula correcta lleva `ax ± b` dentro del logaritmo.)

## 3. Cómo escoger u y dv (regla LIATE)

Elegir `u` según el primer tipo que aparezca en esta lista:

**L**ogaritmo → **I**nversa trigonométrica → **A**lgebraica (polinomio, x, x²) → **T**rigonométrica → **E**xponencial

- `ln x`, `ln(…)` siempre es `u`.
- `x^n · e^(…)`: `u = x^n`, `dv = e^(…) dx`.
- Si sale otra vez una integral por partes (x², x³…), se repite el método.

## 4. Plan para mañana (≈ 2 h)

| Bloque | Tiempo | Qué hacer |
|---|---|---|
| 1. Calentamiento | 15 min | Aprender de memoria la tabla de la sección 2. Tapar el resultado y completarlo. |
| 2. Teoría | 20 min | Leer los ejemplos de las págs. 686–688 del libro (incluye ∫ x²e^(2x+1) dx, que se hace con partes dos veces). Re-hacer sin mirar el ejemplo de y³ ln y. |
| 3. Rehacer clase | 25 min | Rehacer sin mirar tus 4 ejemplos de la sección 1. Compararlos con el cuaderno. |
| 4. Práctica guiada | 40 min | Hacer los ejercicios del nivel A y B (sección 5). |
| 5. Reto | 20 min | Nivel C: repetir partes, definidas, áreas. |

## 5. Ejercicios del libro (Problemas 15.1, pág. 688)

Al final de cada nivel van las respuestas para **verificar después** de intentarlos.

### Nivel A: básicos (x·exponencial y logaritmos)
- **3.** ∫ x e^(−x) dx
- **4.** ∫ x e^(−5x) dx
- **5.** ∫ y³ ln y dy *(ya lo viste en clase, haz el 6 en su lugar)*
- **6.** ∫ x² ln x dx
- **7.** ∫ ln(4x) dx
- **8.** ∫ t/eᵗ dt
- **13.** ∫ (ln x)/x² dx
- **14.** ∫ (3x+5)/e^(2x) dx

### Nivel B: con sustitución dentro (como el 12x/√(1+4x) de clase)
- **9.** ∫ 3x√(2x+3) dx
- **10.** ∫ 12x/√(1+4x) dx *(ya hecho en clase: rehacer)*
- **11.** ∫ x/(5x+2)³ dx
- **12.** ∫ ln(x+1)/(2(x+1)) dx *(pista: es más sencillo por sustitución)*
- **20.** ∫ (ln x)² dx *(partes dos veces)*
- **21.** ∫ 3(2x−2) ln(x−2) dx
- **22.** ∫ x eˣ/(x+1)² dx
- **26.** ∫ x² e^(3x) dx
- **27.** ∫ x³ e^(x²) dx *(u = x², dv = x e^(x²) dx)*

### Nivel C: definidas, áreas y aplicaciones
- **15.** ∫₁² 4x e^(2x) dx
- **16.** ∫₁² 2x e^(−3x) dx
- **17.** ∫₀¹ x e^(−x²) dx
- **31.** Área limitada por el eje x, y = ln x y la recta x = e².
- **32.** Área entre y = x²eˣ, el eje x, x = 0 y x = 1.
- **33.** Área entre y = x² ln x, el eje x, x = 1 y x = 2.
- **34.** Excedente de los consumidores con p = 10(q+10)e^(−0,1q+1), q = 20 *(aplicación de economía, se pregunta mucho)*.
- **35 y 36.** Demostraciones con partes (ingreso total y ∫[f + f′]eˣ).

### Respuestas para verificar

| N.º | Respuesta |
|---|---|
| 3 | −(x+1)e^(−x) + C |
| 4 | −(5x+1)e^(−5x)/25 + C |
| 5 | (y⁴/16)(4 ln y − 1) + C |
| 6 | (x³/9)(3 ln x − 1) + C |
| 7 | x(ln 4x − 1) + C |
| 8 | −(t+1)e^(−t) + C |
| 9 | (3/5)(2x²+x−3)√(2x+3) + C |
| 10 | 6x√(1+4x) − (1+4x)^(3/2) + C |
| 11 | −(5x+1)/(25(5x+2)²) + C |
| 13 | −(ln x + 1)/x + C |
| 14 | −(6x+13)e^(−2x)/4 + C |
| 20 | x[(ln x)² − 2 ln x + 2] + C |
| 26 | e^(3x)(9x²−6x+2)/27 + C |
| 27 | ½(x²−1)e^(x²) + C |
| 15 | 3e⁴ − e² ≈ 156,41 |
| 16 | (2/9)(4e³−7)e^(−6) ≈ 0,0404 |
| 17 | (1 − e^(−1))/2 ≈ 0,316 |
| 31 | 1 + e² ≈ 8,389 |
| 32 | e − 2 ≈ 0,718 |
| 33 | (8/3)ln 2 − 7/9 ≈ 1,071 |

(Respuestas calculadas con sympy; los 12, 21, 22, 34 los puedes comprobar derivando el resultado.)

## 6. Autoevaluación (marca al terminar)

- [ ] Sé la fórmula ∫u dv = uv − ∫v du sin mirar.
- [ ] Sé escoger u con LIATE.
- [ ] Puedo hacer x·e^(ax+b) con la regla del 1/a.
- [ ] Puedo hacer ln(x) y ln(ax) sin buscar.
- [ ] Sé evaluar una definida (límites) después de integrar.
- [ ] Hice al menos 5 de B y 3 de C.

## 7. Lo que sigue

La siguiente sección del libro es **15.2 Integración mediante fracciones parciales** (pág. 689+). En el repositorio ya tienes `INTEGRACION FRACCIONES PARCIALES-APROXIMADA.pdf` para empezar.
