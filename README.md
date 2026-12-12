# Ecuación de Burgers: Método Pseudoespectral con RK4 y Análisis de Tygers

**Autores:** Joaquin Arango, Juan Cruz Callejo, Maximo Ballestrero

## Descripción
Este repositorio reúne el desarrollo numérico y la presentación de defensa sobre la **ecuación de Burgers** en dominio periódico $[-\pi, \pi)$:
- **Caso lineal** ($\partial_t u + c\,\partial_x u = 0$): análisis por características, onda viajera y relación de dispersión $\omega = ck$ en el espacio $(k, \omega)$.
- **Caso no lineal** ($\partial_t u + (c + u)\,\partial_x u = 0$): acoplamiento de modos, cascada energética, formación de choques, *dealiasing* $2/3$, fenómenos de truncamiento/Gibbs, generación de *tygers* y efecto de traslación de marco de referencia.

## Contenido del repositorio
- `G11_TPF.ipynb`: Jupyter Notebook con la implementación numérica, simulaciones, espectros espacio-temporales y visualizaciones.
- `Ecuación de Burgers - Defensa TP Final (G11).pptx`: Presentación de la defensa del TP final.

## Esquema numérico y experimentos
- **Grilla y tiempo:** $N = 512$ puntos uniformes en $[-\pi, \pi)$ (`endpoint=False`), integración temporal con **Runge-Kutta de orden 4 (RK4)**, $\Delta t = 10^{-3}$ hasta $t = 15$ ($15\,000$ pasos).
- **Método pseudoespectral:** derivadas espaciales en Fourier y evaluación del término no lineal vía FFT/IFFT con filtro de *dealiasing* de los $2/3$ ($K_G = N/3$).
- **Configuraciones evaluadas:**
  - Velocidades de advección $c = 0$ y $c = 1$.
  - Condición inicial base: $u_0(x) = \frac{1}{20}\sin(x) + \frac{1}{40}\sin(2x)$.
  - Experimento de mayor amplitud ($5\times$): $u_0(x) = \frac{1}{4}\sin(x) + \frac{1}{8}\sin(2x)$.

## Resultados clave
- En el régimen lineal la solución se traslada sin deformarse y la energía en $(k, \omega)$ se concentra sobre $\omega = ck$.
- En el régimen no lineal las amplitudes distintas deforman el perfil y transfieren energía hacia modos altos hasta el corte $K_G$, donde el truncamiento y el fenómeno de Gibbs dan lugar a *tygers* (que aparecen más temprano al aumentar la amplitud inicial).
- Modificar $c$ rota la firma espectral en $\omega$ (sobre $\omega = ck$), pero no altera la dinámica interna controlada por $u\,\partial_x u$.

## Uso
1. Clonar el repositorio e instalar las dependencias de Python utilizadas en el notebook (`numpy`, `matplotlib`, etc.).
2. Ejecutar las celdas de la Jupyter Notebook para reproducir las simulaciones y gráficos.
