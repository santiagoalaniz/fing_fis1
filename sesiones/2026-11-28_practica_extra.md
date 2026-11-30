# Práctica extra · 1 ejercicio por tema de hoy

Uno por cada idea de hoy: **encuentro** (§2), **velocidad relativa** (§3) y **poleas** (§4). Unos 15 min cada uno.

Figuras en `~/Downloads/Física 1 - Colección de Exámenes, 2010-2025.pdf`: D23 pág. 137, D22 pág. 128, D25 pág. 166.

Las soluciones están **al final**: no bajes hasta terminar los tres.

## 1 · Encuentro (§2) · D23-1

> Un cuerpo A se suelta desde el reposo a una altura $h_0$ y **al mismo tiempo** se lanza un proyectil B desde el suelo con velocidad $v_0$ a 30° de la horizontal. A está en la vertical de un punto del suelo a cierta distancia horizontal de B. Si los cuerpos se encuentran, ¿a qué altura h lo hacen?
>
> a) $h = h_0\left(1 + \dfrac{g h_0}{2v_0^2}\right)$ b) $h = h_0 - \dfrac{v_0^2}{g}$ c) $h = h_0\left(1 - \dfrac{2 g h_0}{v_0^2}\right)$ d) $h = \dfrac{v_0^2}{g}$ e) $h = \dfrac{h_0^2 g}{2v_0^2}$

**Planteo:**

**Respuesta:**   · tiempo: 

## 2 · Velocidad relativa (§3) · D22-2

> En un shopping, una chica está parada sobre una escalera mecánica que **sube** y se cruza con su padre, parado sobre la escalera de al lado, que **baja**. Las dos escaleras forman θ = 42° con la horizontal y se mueven a 0,75 m/s. Según la figura, la de la hija sube hacia la derecha y la del padre baja hacia la derecha; î es horizontal y ĵ vertical. ¿Velocidad de la hija **respecto al padre**? (m/s)
>
> a) 1,0 î + 0,56 ĵ b) 1,0 î − 1,1 ĵ c) 1,0 ĵ d) −0,56 ĵ e) −1,0 î + 1,0 ĵ

**Planteo:**

**Respuesta:**   · tiempo: 

## 3 · Poleas (§4) · D25-2

> $m_1$ está sobre un plano inclinado liso (θ = 30°). Una cuerda pasa por una polea en lo alto del plano y lo une a $m_2$, que está sobre una mesa horizontal lisa. Otra cuerda pasa por una polea en el otro borde de la mesa y une $m_2$ con $m_3$, que cuelga. Poleas ideales. Si $m_1 = m_2 = M$, ¿cuánto tiene que valer $m_3$ para que $m_1$ acelere a $g/2$ **cuesta arriba**?
>
> a) M/4 b) 8M/3 c) M/2 d) 11M/5 e) 3M

**Planteo:**

**Respuesta:**   · tiempo: 

## Corrección

| Ej. | Mi respuesta | V1 | ✓/✗ | Qué idea faltaba |
|---|---|---|---|---|
| D23-1 | | | | |
| D22-2 | | | | |
| D25-2 | | | | |

&nbsp;

&nbsp;

&nbsp;

---

# Soluciones

## D23-1 → **c** ✔ (V1 = c)

1. **Encuentro = misma posición en el mismo t.** En x, B tiene que recorrer la distancia hasta la vertical de A. En y, las dos alturas tienen que coincidir.
2. **Alturas:** $y_A = h_0 - \tfrac12 g t^2$ y $y_B = v_0\sin30°\,t - \tfrac12 g t^2$.
3. **Igualar:** el término $\tfrac12 g t^2$ **se cancela**, y queda $h_0 = \tfrac{v_0}{2}\,t$, o sea $t = \dfrac{2h_0}{v_0}$.
4. **Altura de encuentro:** $h = h_0 - \tfrac12 g\left(\dfrac{2h_0}{v_0}\right)^2 = h_0 - \dfrac{2 g h_0^2}{v_0^2} = h_0\left(1 - \dfrac{2 g h_0}{v_0^2}\right)$.

**Idea clave:** si dos cuerpos caen al mismo tiempo, la gravedad los afecta igual y en la resta se cancela. Por eso el encuentro se decide con las velocidades iniciales.

## D22-2 → **c) 1,0 ĵ** ✔ (V1 = c)

1. **Hija:** sube hacia la derecha, $\vec v_H = 0{,}75(\cos42°\,\hat\imath + \sin42°\,\hat\jmath)$.
2. **Padre:** baja hacia la derecha, $\vec v_P = 0{,}75(\cos42°\,\hat\imath - \sin42°\,\hat\jmath)$.
3. **Hija respecto al padre:** $\vec v_{H/P} = \vec v_H - \vec v_P = 2 \cdot 0{,}75\sin42°\,\hat\jmath = 1{,}0\,\hat\jmath$.

**Idea clave:** "X respecto a Y" $= \vec v_X - \vec v_Y$. Las componentes horizontales son iguales y se cancelan, y las verticales son opuestas y se suman.

## D25-2 → **e) 3M** ✔ (V1 = e)

1. **Sentidos:** si $m_1$ sube hacia la polea, $m_2$ se mueve hacia la derecha y $m_3$ **baja**. Es $m_3$ el que mueve todo. Las tres masas tienen la misma $a = g/2$, porque la cuerda es inextensible.
2. **Newton, cada uno en su sentido de movimiento:**
   - $m_1$: $T_1 - Mg\sin30° = Ma$
   - $m_2$: $T_2 - T_1 = Ma$
   - $m_3$: $m_3 g - T_2 = m_3 a$
3. **Sumar las tres:** las tensiones se cancelan y queda $m_3 g - \tfrac{Mg}{2} = (m_3 + 2M)\,\tfrac{g}{2}$.
4. **Despejar:** $m_3 - \tfrac{M}{2} = \tfrac{m_3}{2} + M$, así que $\tfrac{m_3}{2} = \tfrac{3M}{2}$ y $m_3 = 3M$.

**Idea clave:** si las masas van en cadena con la misma $|a|$, **sumá las ecuaciones**: las tensiones se cancelan y queda (fuerzas que mueven − fuerzas que frenan) = (masa total)·a.
