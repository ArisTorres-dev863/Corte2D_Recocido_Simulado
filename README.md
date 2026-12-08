# Corte de láminas de colores con Recocido Simulado (SA)

Programa de escritorio (Python + Tkinter) que resuelve un problema de **corte 2D (2D-CSP)**:
acomodar las franjas de colores de un pedido en láminas rectangulares usando **el menor número
de láminas posible**, con cortes tipo guillotina. La búsqueda se hace con **Recocido Simulado**
(*Simulated Annealing*), basado en el capítulo 4 de:

> Yang, X.-S. (2014). *Nature-Inspired Optimization Algorithms*. Elsevier.

## Contenido de la carpeta

| Archivo | Qué es |
|---|---|
| `app_corte_2d_recocido.py` | El programa completo (lógica + ventana). |
| `ejemplos/ejemplo_doctor.txt` | Pedido del pizarrón: lámina 200 × 300, franjas de 5 cm. |
| `ejemplos/01_pizarron_rojo_azul.txt` | Piezas largas rojo-azul, franjas de 5 cm. |
| `ejemplos/06_sin_rotacion.txt` | Franjas de 10 cm, donde FFD no llega al mínimo. |
| `ejemplos/pedido_dificil.txt` | 4 piezas, 3 colores, franjas de 15 cm (el más difícil). |

## Requisitos

```
pip install numpy pandas matplotlib
```
Tkinter ya viene incluido con Python en Windows.

## Cómo usarlo

**Con ventana:**
```
python app_corte_2d_recocido.py
```
1. **📂 Cargar pedido .txt**: elegir un archivo de la carpeta `ejemplos`.
2. Ajustar los hiperparámetros con las barras (opcional).
3. **▶ Calcular**.
4. Ver las pestañas **Planos de corte**, **Convergencia** y **Tabla**. Con **💾 Exportar CSV** se
   guarda la tabla de cortes.

**Por consola (sin ventana):**
```
python app_corte_2d_recocido.py --consola ejemplos\ejemplo_doctor.txt
```

## Formato del pedido (.txt)

```
Unidad cm
Lamina 200 300          // ancho y alto de la lámina
Franja 5                // alto de cada franja
Rotacion si             // si / no: permitir girar franjas 90°
// nombre   ancho  alto  cantidad  colores
P120x90     90     120   5         r-b
P90x60      60     90    10        r-b
#
```
- Colores: `r` rojo, `b` / `a` azul, `v` verde, `n` negro, `g` gris, `w` blanco, `y` amarillo.
- Cada pieza se divide en franjas de `Franja` cm de alto; los colores se van alternando
  (r, b, r, b, …). Si el alto no es múltiplo de la franja, la última franja es más angosta.
- Cada color se corta en sus propias láminas (un problema por color).
- También se puede poner una lámina distinta por color: `Lamina rojo 300 200`.
- Las líneas que empiezan con `//` son comentarios; `#` marca el final.

## ¿Qué es el recocido simulado?

Imita el **recocido de metales**: se calienta el metal y se enfría lentamente para que sus átomos
se acomoden en un estado de mínima energía. En optimización:

| Metalurgia | Este problema |
|---|---|
| Estado de los átomos | Una solución (orden + rotaciones de las franjas) |
| Energía | −F (menos aptitud = más energía) |
| Mover un átomo | Generar una solución **vecina** |
| Temperatura T | Qué tanto se permite aceptar soluciones peores |
| Enfriamiento lento | Bajar T poco a poco: T ← α·T |

**Criterio de Metropolis**, con Δf = F(actual) − F(vecina):
- Si Δf ≤ 0 (la vecina es igual o mejor), se acepta siempre.
- Si Δf > 0 (es peor), se acepta si `exp(−Δf / T) > r`, con r aleatorio entre 0 y 1.

Con T alta se aceptan muchas soluciones peores (**explora**); con T baja casi solo mejoras
(**explota**). Así puede salir de óptimos locales.

## Cómo funciona el programa

### 1. Representación de una solución
- **Orden**: permutación de las franjas, por ejemplo `[4, 0, 2, 1, 3]`.
- **Rotaciones**: un bit por franja (0 = normal, 1 = girada 90°).

### 2. Decodificador guillotina (de solución a plano de corte)
Las franjas se colocan en el orden de la solución, cada una en la **primera lámina donde quepa**
(First-Fit):
- **BSSF** (*Best Short Side Fit*): de los huecos libres se elige el que le queda más justo.
- **SLAS** (*Shorter Leftover Axis Split*): el sobrante se divide con un corte recto de borde a
  borde (guillotina), generando dos huecos nuevos.

### 3. Función de aptitud (mayor = mejor)
```
F = 100 · aprovechamiento + 14 · (1 − uso de la última lámina)
```
- *Aprovechamiento* = área de franjas / área de láminas usadas (premia usar menos láminas).
- El segundo término premia dejar la última lámina casi vacía, para poder eliminarla.
- Los pesos (100 y 14) se pueden cambiar en la ventana.

### 4. Movimientos a una solución vecina (`neighbor`)
Se aplica **uno** de estos cambios pequeños:
- **Rotación** (probabilidad *P. Mov. Rotación*): girar 90° una franja al azar.
- **Intercambio**: cambiar de lugar dos franjas del orden.
- **Inserción**: sacar una franja y meterla en otra posición.

### 5. Ciclo del recocido (`run_annealing`)
```
1. Solución inicial = orden FFD (nunca termina peor que FFD)
2. T0 = −Δf_promedio / ln(p0)   (Δf_promedio: cuánto empeoran unos movimientos de prueba)
3. Mientras queden evaluaciones y T > T_final:
     repetir "Iter. por temp." veces:
         generar vecina, calcular Δf, aceptar o no (Metropolis)
         guardar la mejor solución vista
     T ← α · T                  (enfriamiento geométrico)
4. Regresar la mejor solución
```
Semilla fija (42): los resultados se pueden repetir.

### 6. Referencias de comparación
- **FFD** (*First-Fit Decreasing*): franjas ordenadas de mayor a menor área, con el mismo
  decodificador. Es la heurística base.
- **L0** = techo(área total de franjas / área de una lámina): mínimo teórico de láminas.

## Hiperparámetros (barras de la ventana)

| Parámetro | Valor inicial | Rango | Qué controla |
|---|---|---|---|
| Evaluaciones | 6000 | 1000 – 30000 | Total de soluciones que se prueban |
| Enfriamiento α | 0.95 | 0.70 – 0.99 | Qué tan rápido baja T (más cerca de 1 = más lento) |
| Iter. por temp. | 60 | 10 – 300 | Vecinas que se prueban en cada temperatura |
| Acept. inicial p0 | 0.80 | 0.30 – 0.99 | Probabilidad inicial de aceptar una solución peor (fija T0) |
| P. Mov. Rotación | 0.20 | 0 – 0.8 | Probabilidad de que el movimiento sea girar una franja |

## Resultados con los ejemplos (semilla 42)

| Pedido | L0 | FFD | SA | Aprovechamiento SA |
|---|---|---|---|---|
| ejemplo_doctor | 2 | 2 | 2 | 90.00 % |
| 01_pizarron_rojo_azul | 6 | 6 | 6 | 70.83 % |
| 06_sin_rotacion | 2 | 3 | **2** | 90.00 % |
| pedido_dificil | 6 | 8 | 8 | 65.7 % |

En `06_sin_rotacion` el SA baja el color rojo de 2 láminas a 1 (95 % de aprovechamiento).
En `pedido_dificil` no logra mejorar a FFD: muchos movimientos no cambian nada (por ejemplo,
intercambiar dos franjas iguales), así que la búsqueda se queda caminando sobre "mesetas".

## Pestañas de la ventana

- **Planos de corte**: cada lámina con sus franjas pintadas del color real; el rayado gris es la
  merma. Al dar clic en una franja se muestra su tamaño y posición.
- **Convergencia**:
  - Arriba: aprovechamiento de la **mejor solución** y de la **solución actual** contra el número
    de soluciones evaluadas, con FFD como referencia. Las caídas de la línea "actual" son
    soluciones peores que se aceptaron a propósito.
  - Abajo: **temperatura** (escala logarítmica, baja en línea recta por el enfriamiento
    geométrico) y **% de movimientos aceptados** en cada temperatura.
- **Tabla**: cada corte (color, lámina, pieza, medidas, rotación, posición, área).
