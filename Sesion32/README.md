# Sesión 32 — Introducción a las pruebas de rendimiento

Presentación de **12 diapositivas** para una clase de 80 minutos: revisión, logro, saberes previos, utilidad, teoría, cierre y referencias. Es una **introducción**: una idea por diapositiva. Esta sesión **no tiene práctica**.

La revisión resume la Sesión 31 en tres diapositivas:

1. **App Engine y Cloud Run.** Qué se sube en cada uno, con qué comando y qué URL devuelve; los dos son sin servidores y `--max-instances` pone un tope.
2. **Revisiones y tráfico.** Una revisión por cambio, `--no-traffic` y un canary del 10 %.
3. **Apache Bench.** `ab -n 200 -c 20` y cómo leer `Failed requests`, `Requests per second` y `95%`. Termina con las dos preguntas del día.

Los saberes previos preguntan qué es una prueba de carga, qué es una instancia y qué hacen `ab` y `--max-instances`.

La teoría tiene tres diapositivas:

1. **Funcionales y no funcionales.** `curl $CR/menu` responde «¿hace lo que debe?» con sí o no. Las no funcionales responden «¿qué tan bien lo hace?» con un número y una meta: rendimiento, disponibilidad y seguridad. Hoy, rendimiento.
2. **Carga y estrés.** Dos gráficos de usuarios en el tiempo: la carga que se espera y una carga que sube hasta romper.
3. **Los tres números.** Peticiones por segundo, tiempo de respuesta y errores. Por qué el p95 y no el promedio, con 100 peticiones ordenadas.

- [Diapositivas PDF](slides/build/S32.pdf)
- [Fuente editable LaTeX](slides/slides.tex)
- [Respuestas para el docente](respuestas.md)

## Distribución sugerida

| Bloque | Diapositivas | Minutos |
| --- | --- | ---: |
| Revisión | 1–4 | 15 |
| Logro, saberes previos y utilidad | 5–7 | 10 |
| Teoría: funcionales y no funcionales, carga y estrés, tres números | 8–10 | 45 |
| Cierre | 11–12 | 10 |

## Compilar

```bash
cd slides
latexmk -xelatex -interaction=nonstopmode -output-directory=build slides.tex
cp build/slides.pdf build/S32.pdf
```
