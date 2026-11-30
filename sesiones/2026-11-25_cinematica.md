# Sesión 1 · Mié 25/11 📖 · §2–3 Cinemática y movimiento relativo (1–2 h)

Formato de día de semana: lectura + explicación + 1–2 ejercicios guiados leyendo la solución (ver `../ROADMAP.md`).

**Por qué este tema primero:** desde 2022, los ej. 1–3 del examen son casi siempre §2 (cinemática) o §3 (velocidad relativa): ~2,3 por examen. Son los más fáciles y dan 2–3 de las 7 que hacen falta.

Fuentes: `../MEGARESUMEN.md` §2 (línea 69) y §3 (línea 109). Enunciados: `~/Downloads/Física 1 - Colección de Exámenes, 2010-2025.pdf` (D22 = 22/12/2022, J24 = 1/8/2024).

---

## Parte 1 · La idea (15 min)

**Tiro oblicuo = dos movimientos independientes que comparten t**
- En x, velocidad constante: `x = v0·cosθ·t`
- En y, MRUA con a = −g: `y = h + v0·sinθ·t − ½·g·t²`

**Receta:** un solo origen y un t = 0 → escribir x(t), y(t) → traducir la condición de la letra a ecuaciones → despejar.

**Atajos:**
- Si no piden el tiempo: `vy² = vy0² + 2·a·Δy`.
- Si la incógnita es el ángulo: despejar t de x, sustituir en y, usar `1/cos²θ = 1 + tan²θ` → cuadrática en tanθ.

**§3 Movimiento relativo:** `v(A/T) = v(A/B) + v(B/T)`; el subíndice del medio se cancela.

---

## Parte 2 · Guiado 1: D22-1 (dic 2022, ej. 1)

> Proyectil desde una plataforma de h = 4,9 m con v0 = 19,6 m/s a 60°. ¿Ángulo con la horizontal al llegar al suelo?
> a) 42° b) 46° c) 57° d) 78° e) 63°

1. `vx = 19,6·cos60° = 9,8 m/s` (constante); `vy0 = 19,6·sin60° = 16,97 m/s`.
2. Sin tiempo: `vy² = 16,97² + 2·(−9,8)·(−4,9) = 288 + 96 = 384` → `vy = −19,6 m/s`.
3. `tanθf = 19,6/9,8 = 2` → **θf = 63° → e** ✔

**Idea clave:** vx no cambia; para cambiar de altura, `v² = v0² + 2aΔy`.

---

## Parte 3 · Guiado 2: J24-2 (ago 2024, ej. 2)

> Nadador salta con v0 = 2,0 m/s y ángulo α > 0. A h = 5,0 m por debajo hay una plataforma de ancho d = 2,0 m que debe evitar para caer en el agua en el punto A (borde). ¿α?
> a) 15,6° b) 35,7° c) 5,4° d) 24,4° e) 72,0°

1. Condición: cuando y = −5, x = 2.
2. x: `2 = 2·cosα·t` → `t = 1/cosα`. y: `−5 = 2·sinα·t − 4,9·t²`.
3. Sustituir: `−5 = 2·tanα − 4,9·(1 + tan²α)` → con T = tanα: `4,9T² − 2T − 0,1 = 0`.
4. `T = (2 ± 2,44)/9,8` → T = 0,453 → **α = 24,4° → d** ✔ (la otra raíz da ángulo negativo).

Verificado con la tabla V1 (Ej. 2 = d) y numéricamente (x = 2 m ⇒ y = −5,00 m).

**Idea clave:** incógnita ángulo → `1 + tan²` → cuadrática en tan.

---

## Parte 4 · Cierre

1. x e y separados, solo comparten t.
2. Sin tiempo: `v² = v0² + 2aΔy`.
3. Ángulo incógnita: `1/cos² = 1 + tan²`.
4. Relativa: `A/T = A/B + B/T`.

**Opcional hoy:** D22-2 (escaleras mecánicas, velocidad relativa) guiado.

**Sáb 28/11 ⏱ (práctica cronometrada):** D24-2, F25-2, F26-2, J25-2 (§2–3) · F25-3, D25-2, J22-4 (§4–5, se leen el vie 27).
