# Sesión 35 — Resumen del curso, roles en equipos de desarrollo e IA

Presentación de **23 diapositivas** para la última clase del curso: resumen del curso, teoría, despedida y referencias. Las diapositivas **no tienen práctica** ni revisión de la sesión anterior. Es nivel principiante: una idea por diapositiva y poco texto.

**Resumen del curso** (sin preguntas)

1. **Ocho temas.** Un mapa del curso: Linux y virtualización (S01–S06), servicios y redes (S07–S11), la nube y Google Cloud (S12–S20), aplicaciones y datos (S21–S24), supervisión y disponibilidad (S25–S26), contenedores (S27–S31), pruebas de rendimiento (S31–S33) y automatización e IA (S34).
2. **Una diapositiva por tema**, con un diagrama y lo más importante de cada uno.

**Roles en un equipo de desarrollo**

Las imágenes de los roles salen de `user_roles/` del proyecto **rgap System Modeler**, convertidas a PNG en `slides/assets/roles/`.

1. **Seis áreas.** Producto y gestión, diseño, desarrollo, calidad, infraestructura y nube, y datos e IA.
2. **Cuatro diapositivas de roles**, seis por diapositiva, con qué hace cada uno. Se marcan como nuevos el ingeniero de IA y el *forward deployed engineer*.
3. **Una funcionalidad, de la idea a producción.** Del product owner al SRE.
4. **Qué rol usa lo que viste en el curso.** Cada tema con el puesto que lo usa a diario.

**Simulaciones laborales**

1. **No Country** (`nocountry.tech`): simulaciones remotas, gratuitas y de 5 semanas, en equipos con roles distintos, sobre un desafío de negocio real, con Demo Day y Showcase.

**IA avanzada y la nube**

1. **Por qué importa saber configurar servicios.** Lo que la IA escribe rápido contra lo que tú decides (IAM, firewall, región, costo y claves), con un caso: falta `roles/cloudsql.client`.

**Despedida**

Última sesión del curso: un agradecimiento, lo recorrido (de una VM en VirtualBox a una API en Cloud Run) y tres consejos para seguir: desplegar un proyecto propio, sumarse a una simulación laboral y borrar los recursos que ya no se usen.

- [Diapositivas PDF](slides/build/S35.pdf)
- [Fuente editable LaTeX](slides/slides.tex)

## Distribución sugerida

| Bloque | Diapositivas | Minutos |
| --- | --- | ---: |
| Resumen del curso | 2–10 | 25 |
| Teoría: roles en un equipo de desarrollo | 11–18 | 25 |
| Teoría: simulaciones laborales | 19–20 | 10 |
| Teoría: IA y la nube | 21 | 10 |
| Despedida y referencias | 22–23 | 10 |

Los datos de No Country cambian con el tiempo: conviene revisarlos en `nocountry.tech` antes de la clase.

## Compilar

```bash
cd slides
latexmk -xelatex -interaction=nonstopmode -output-directory=build slides.tex
cp build/slides.pdf build/S35.pdf
```
