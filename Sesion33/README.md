# Sesión 33 — Pruebas de rendimiento: aplicaciones y red

Presentación de **21 diapositivas** para una clase de 80 minutos: revisión, logro, saberes previos, utilidad, teoría, cierre y referencias. Las diapositivas **no tienen práctica**; la guía de la carpeta `practica_cafe_nube/` queda aparte. Es nivel principiante: una idea por diapositiva y poco texto.

Empieza con un **mapa de las pruebas**, que ordena toda la sesión. En rojo está lo que se prueba hoy: el rendimiento de aplicaciones (carga y estrés) y el rendimiento de red.

```text
Pruebas
├── Pruebas de red
│   ├── Conectividad
│   ├── Rendimiento                 <- hoy
│   └── Seguridad
│
└── Pruebas de aplicaciones
    ├── Funcionales
    └── No funcionales
        ├── Seguridad
        ├── Usabilidad
        ├── Compatibilidad
        └── Rendimiento             <- hoy
            ├── Carga (Load)
            └── Estrés (Stress)
```

Después explica las pruebas de aplicaciones: las funcionales y los cuatro tipos de no funcionales, con una pregunta por tipo. Dos diapositivas revisan la Sesión 32: carga y estrés, y los tres números, señalados en el resultado de `ab -n 100 -c 10` (100 peticiones en 1 segundo: 100 por segundo). La última termina con una hipótesis (p95 de menos de 300 ms y menos de 1 % de errores con 10 peticiones a la vez) y la conclusión según los resultados: se cumple.

Los saberes previos son tres preguntas: qué hacen `-n` y `-c` en `ab`, qué hace `ping` y qué diferencia hay entre una región y una zona.

**Pruebas de rendimiento de aplicaciones** (las abre una diapositiva con ese título)

1. **Cuatro herramientas.** `ab` y k6 para el rendimiento de aplicaciones; `ping` e iperf3 para el rendimiento de red. Una pregunta por herramienta.
2. **Usuarios virtuales: k6 y Playwright.** Qué es un usuario virtual. k6 manda peticiones a la API; Playwright maneja un navegador y se usa sobre todo en pruebas funcionales. Playwright solo se menciona: no se usa en la guía.
3. **k6.** El guion de carga en tres partes (cuántos usuarios, la meta y qué hace cada uno). Cómo correrlo, leer el resultado y hacer la prueba de estrés está en la guía aparte.

**Pruebas de red**

1. **Pruebas de red.** Qué son y sus tres tipos: conectividad (¿se comunican?), rendimiento (¿qué tan bien?) y seguridad (¿solo pasa lo permitido?). Va justo antes de la diapositiva que abre «Pruebas de rendimiento de red».
2. **Tres medidas.** Latencia, ancho de banda y pérdida de paquetes, con un ejemplo de cada una.
3. **Copiar un archivo de 1 GB.** Bits y bytes: 8 segundos a 1 Gbit/s y 80 segundos a 100 Mbits/s.
4. **iperf3.** Un servidor que espera y un cliente que manda datos. Solo se lee `Bitrate`.
5. **Misma zona y otra región.** Latencia, ancho de banda y cuánto tarda en copiarse 1 GB en cada caso.
6. **Performance Dashboard.** Qué es, para qué sirve y dónde está.

- [Diapositivas PDF](slides/build/S33.pdf)
- [Fuente editable LaTeX](slides/slides.tex)
- [Respuestas para el docente](respuestas.md)

## Guía aparte: ¿cuánto aguanta Café Nube? Carga, estrés y red

No se presenta en las diapositivas. La guía completa está en [`practica_cafe_nube/README.md`](practica_cafe_nube/README.md). Los estudiantes suben la API de Café Nube de la Sesión 31 a Cloud Run con una sola instancia, la prueban con `ab` y k6, buscan su punto de quiebre y miden con `ping` e iperf3 la red entre tres VMs.

Se hace en **Cloud Shell**, en un proyecto de Google Cloud. k6 corre con Docker, que Cloud Shell ya trae.

| Archivo | Qué contiene |
| --- | --- |
| [`carga.js`](practica_cafe_nube/carga.js) | Guion de k6: 20 usuarios durante 30 s, con la meta p95 < 300 ms y menos de 1 % de errores |
| [`estres.js`](practica_cafe_nube/estres.js) | Guion de k6: los usuarios suben de 0 a 200, sin pausa, con la misma meta |

La API no cambia: se construye desde [`../Sesion31/practica_cafe_nube/cloudrun/`](../Sesion31/practica_cafe_nube/cloudrun).

| Prueba | Qué se hace | Qué se ve |
| --- | --- | --- |
| 1 | `gcloud run deploy` con `--max-instances 1` y `curl` | El menú: una prueba de aplicación, funcional |
| 2 | `ab -n 1000 -c 20` y k6 con `carga.js` | Los tres números en las dos herramientas, y si cumple la meta |
| 3 | k6 con `estres.js` | Si cumple la meta con hasta 200 usuarios, y los gráficos de **Cloud Run > Métricas** |
| 4 | `ping` e `iperf3` entre `servidor`, `cliente-cerca` y `cliente-lejos` | Latencia y ancho de banda en la misma zona y en otra región |
| 5 | **Performance Dashboard**, pestaña **Google Cloud** | La latencia que mide Google entre `us-central1` y `southamerica-west1` |

Termina con un reto: repetir la prueba de estrés con `--max-instances 3`. La solución está en [respuestas.md](respuestas.md).

## Distribución sugerida

| Bloque | Diapositivas | Minutos |
| --- | --- | ---: |
| Mapa, pruebas de aplicaciones y revisión | 1–5 | 15 |
| Logro, saberes previos y utilidad | 6–8 | 8 |
| Teoría: herramientas, usuarios virtuales y k6 | 9–12 | 20 |
| Teoría: pruebas de red | 13–19 | 30 |
| Cierre | 20–21 | 7 |

## Compilar

```bash
cd slides
latexmk -xelatex -interaction=nonstopmode -output-directory=build slides.tex
cp build/slides.pdf build/S33.pdf
```
