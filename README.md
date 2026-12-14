# VAR frente a proyecciones locales: Una simulación

Cuaderno de Python que compara dos formas de estimar cómo responde la inflación a una subida sorpresa de tipos: Un VAR y las proyecciones locales (LP) de Jordà (2005). Los datos son simulados, así que la respuesta verdadera se conoce de antemano y se puede medir cuánto se equivoca cada método.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fderojas/var-vs-proyecciones-locales/blob/main/var_vs_proyecciones_locales.ipynb)

![Respuesta de la inflación estimada con un VAR(4), proyecciones locales y un VAR(12)](resultados.png)

## El experimento

- **La economía:** Tras una subida sorpresa de tipos de 1 punto, la inflación baja poco a poco, toca fondo a los 8 trimestres con −0,4 puntos porcentuales y vuelve a cero. Encima hay ruido persistente, un AR(1) con coeficiente 0,8.
- **Las muestras:** 2.000 muestras de 200 trimestres, unos 50 años de datos trimestrales.
- **Los estimadores:** En cada muestra se estima la respuesta con un VAR de 4 retardos, con proyecciones locales de 4 retardos y con un VAR de 12 retardos. La sorpresa de tipos se observa directamente y en el VAR va ordenada primero.

## Resultados

Respuesta de la inflación, en puntos porcentuales. RECM es la raíz del error cuadrático medio, que junta el sesgo y la dispersión.

| | Media estimada en el trimestre 8 | RECM en el trimestre 8 | RECM en el trimestre 20 |
|---|---:|---:|---:|
| Respuesta verdadera | −0,40 | | |
| VAR(4) | −0,12 | 0,29 | 0,03 |
| Proyecciones locales | −0,38 | 0,08 | 0,10 |
| VAR(12) | −0,39 | 0,08 | 0,08 |

- El VAR con 4 retardos no llega a captar una caída que toca fondo a los 2 años. De media se queda en −0,12, y su banda del 90 % ni siquiera incluye el −0,40.
- Las proyecciones locales aciertan de media, pero su dispersión crece con el horizonte. En el trimestre 20, su desviación típica es 4,6 veces la del VAR(4).
- Con 12 retardos, el VAR se comporta casi igual que las proyecciones locales, como cabe esperar por el resultado de Plagborg-Møller y Wolf (2021).

Es un único proceso simulado y con un diseño sencillo, así que sirve para ver el mecanismo, no para sacar conclusiones generales. Para eso está el estudio de Li, Plagborg-Møller y Wolf (2024), con miles de procesos calibrados con datos de EE. UU.

## Cómo ejecutarlo

**En el navegador, sin instalar nada:** Pulsa el botón "Abrir en Colab" y luego *Entorno de ejecución → Ejecutar todas*. Tarda unos segundos.

**En tu ordenador:**

```
pip install -r requirements.txt
```

Después abre `var_vs_proyecciones_locales.ipynb` con Jupyter o VS Code y ejecuta todas las celdas. El tamaño de las muestras (`T`), el número de simulaciones (`R`) y la semilla (`SEMILLA`) están en la primera celda de código, y los retardos de cada estimador, en la celda del Monte Carlo.

## Referencias

- Jordà, Ò. (2005). Estimation and Inference of Impulse Responses by Local Projections. *American Economic Review*, 95(1), 161–182. https://doi.org/10.1257/0002828053828518
- Plagborg-Møller, M. y Wolf, C. K. (2021). Local Projections and VARs Estimate the Same Impulse Responses. *Econometrica*, 89(2), 955–980. https://doi.org/10.3982/ECTA17813
- Li, D., Plagborg-Møller, M. y Wolf, C. K. (2024). Local projections vs. VARs: Lessons from thousands of DGPs. *Journal of Econometrics*, 244(2), 105722. Versión abierta: https://arxiv.org/abs/2104.00655

## Créditos

Datos simulados. Código: Fernando de Rojas, con licencia MIT (ver `LICENSE`).
