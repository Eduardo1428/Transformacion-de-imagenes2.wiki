En el anterior apartado se explicaron a detalle las funciones que realizan las primeras cuatro transformaciones que incluirá nuestra interfaz: la inversión horizontal a color y en blanco y negro, así como la inversión vertical a color y en blanco y negro. En este apartado se realizará una comparación de rendimiento entre las computadoras de los miembros del equipo. Esto lo podremos realizar utilizando también el código de paralelización previamente explicado en la biblioteca del `main`, el cual nos permite realizar las cuatro transformaciones para 10 imágenes de gran formato, donde con la ayuda de OpenMP se distribuyen de forma simultánea las cuatro transformaciones en hilos independientes para aprovechar los núcleos del procesador y acelerar la ejecución de cada imagen. Asimismo, en el código se integró la medición del tiempo que tarda en realizarse todo el proceso, con el objetivo de que cada miembro del equipo lo ejecute en su computadora personal y así poder comparar y analizar los tiempos de ejecución.

### 1. Especificaciones de los Equipos Evaluados
Antes de iniciar con los resultados obtenidos, es importante mencionar las características de las computadoras que se utilizaron en estas pruebas. A continuación, se muestra una tabla con las especificaciones de los equipos de los miembros del equipo que ejecutaron el código de procesamiento paralelo:

| Equipo | Procesador (CPU) | Frecuencia de Reloj | Memoria RAM | Sistema Operativo |
| :--- | :--- | :---: | :---: | :---: |
| **Equipo 1 (Andre)** | Apple M1 | 3.2 GHz | 8 GB | macOS |
| **Equipo 2 (Luis)** | 12th Gen Intel(R) Core(TM) i5-12450HX | 1.88 GHz | 16 GB | Windows |
| **Equipo 3 (Eduardo)** | Intel(R) Core(TM) i7-10510U | 2.3 GHz | 16 GB | Windows |


### 2. Resultados de Ejecución (10 Imágenes de Gran Formato)
Cada integrante ejecutó el programa procesando el mismo lote de **10 imágenes BMP de gran formato**, aplicando las primeras cuatro transformaciones en paralelo (generando un total de 40 imágenes de salida). Los tiempos totales obtenidos mediante `omp_get_wtime()` fueron los siguientes:

| Equipo | Procesador | Imágenes Procesadas | Hilos (OpenMP) | Tiempo Total de Ejecución |
| :--- | :--- | :---: | :---: | :---: |
| **Equipo 1 (Andre)** | Apple M1 | 10 (40 salidas) | 4 | **87.10 segundos** |
| **Equipo 2 (Luis)** | Intel Core i5-12450HX | 10 (40 salidas) | 4 | **123.75 segundos** |
| **Equipo 3 (Eduardo)** | Intel Core i7-10510U | 10 (40 salidas) | 4 | **204.41 segundos** |

### 3. Gráfica Comparativa de Tiempos
Ahora que ya vimos los resultados del tiempo de ejecución para el caso de 10 imágenes con 4 transformaciones, y para poder comprender mejor esta diferencia, se muestra la siguiente gráfica comparativa para visualizar de forma más clara los resultados obtenidos:

```mermaid
xychart-beta
    title "Tiempo Total de Ejecución (10 Imágenes - 4 Transformaciones)"
    x-axis ["Andre (Apple M1)", "Luis (i5-12450HX)", "Eduardo (i7-10510U)"]
    y-axis "Tiempo (segundos)" 0 --> 220
    bar [87.10, 123.75, 204.41]
```
### 4. Evidencia de Ejecución en Terminal
A continuación, se presentan las capturas de la salida en terminal obtenidas al finalizar el procesamiento de las 10 imágenes en cada uno de los equipos:

* **Equipo 1 (Andre — Apple M1):**
<img width="1390" height="166" alt="Captura de pantalla 2026-11-13 a la(s) 12 18 38 a m" src="https://github.com/user-attachments/assets/c11f8fa4-e875-498d-9c7b-ee82318e99eb" />

* **Equipo 2 (Luis — Intel Core i5-12450HX):**
<img width="1390" height="166" alt="Captura de pantalla 2026-11-13 a la(s) 12 19 13 a m" src="https://github.com/user-attachments/assets/1791a443-eec7-4cf6-9e2b-b0249a11d2a2" />

* **Equipo 3 (Eduardo — Intel Core i7-10510U):**
<img width="1390" height="166" alt="Captura de pantalla 2026-11-13 a la(s) 12 20 24 a m" src="https://github.com/user-attachments/assets/90f00c4c-9636-42ba-a3fa-9841b8ec6991" />


