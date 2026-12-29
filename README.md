# Buscador de repuestos

Buscador de números de parte por sistema, con pestañas y despieces interactivos. Cada modelo tiene una versión web y un archivo único que funciona sin internet.

| Modelo | Serie | Archivo sin conexión |
|---|---|---|
| 980E-5 | A50108 (AFE75-AG) | `980e-5/Buscador_Repuestos_980E-5.html` |
| 930E-4SE | A31795, A31802 a A31806 (AFE62-BC) | `930e-4/Buscador_Repuestos_930E-4SE.html` |
| 930E-3 | A30445 a A30449, A30451, A30459 a A30461 (AFE52-AU) | `930e-3/Buscador_Repuestos_930E-3.html` |
| HD785-7 | N10001 a N10560 (motor SAA12V140E-3B) | `hd785-7/Buscador_Repuestos_HD785-7.html` |
| Estanque de agua MEGA | MTT20 (HD785-7), MTT13 (HD465-7) y catálogo general IPB-3 | `estanque-mega/Buscador_Repuestos_Estanque_MEGA.html` |

Versión web: https://gcm0909-sudo.github.io/repuestos-komatsu/

## Uso

Descarga el repositorio y abre `index.html` en Chrome o Edge. También puedes descargar y abrir solo el archivo de un modelo.

- Busca por número de parte (completo, parcial o sin guiones) o por descripción en español o inglés.
- Toca un número del dibujo para ver su fila en la tabla, o una fila para ubicarla en el dibujo.

En el HD785-7 varias piezas cambian según la serie del camión o del motor: la tabla muestra el rango cuando no aplica a todas. También muestra si una parte está descontinuada, tiene alternativa o solo se vende en conjunto. Las filas con `*` son conjuntos.

El buscador del estanque MEGA une tres catálogos y permite filtrar por cada uno. Los nombres en español son una traducción de apoyo.

Los datos provienen del catálogo de partes de cada equipo. Confirma el número de parte según la serie antes de pedirlo.
