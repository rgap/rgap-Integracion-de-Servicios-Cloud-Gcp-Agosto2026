# Sesión 34 — Terraform, BigQuery ML y un chatbot con RAG

Presentación de **30 diapositivas** para una clase de 80 minutos: revisión, logro, saberes previos, utilidad, teoría, cierre y referencias. Las diapositivas **no tienen práctica**. Es nivel principiante: una idea por diapositiva y poco texto.

**Revisión: pruebas de red** (Sesión 33)

1. **Pruebas de red.** Sus tres tipos y las tres medidas de rendimiento: latencia, ancho de banda y pérdida de paquetes.
2. **Las tres VMs, en una sola VPC.** Un diagrama de la VPC `default`: es global, con una subred por región. `servidor` (`10.128.0.2`) y `cliente-cerca` en Iowa; `cliente-lejos` (`10.194.0.2`) en Santiago llega a `servidor` por la IP interna.
3. **iperf3, completo.** La salida entera de `iperf3 -c` desde `cliente-lejos`, con dos marcas: arriba, una línea por segundo; abajo, el resumen. Se anota el `Bitrate` de la línea `sender`: el ancho de banda.
4. **Las tres columnas que importan.** `Transfer`, `Bitrate` y `Retr`, con su valor del ejemplo. El resto no hace falta para evaluar.
5. **Cómo evaluar la red entre dos regiones.** Tres pasos: medir lejos, medir cerca y comparar.
6. **Los números y la conclusión.** Latencia, pérdida y ancho de banda cerca y lejos. Conclusión: lejos la red funciona, pero es más lenta; las máquinas que se comunican mucho van en la misma región.

Los saberes previos son tres preguntas: cómo crear las 3 VMs de la práctica pasada en otro proyecto, qué hace un `SELECT` en BigQuery y si un chatbot supo responder algo de una empresa.

**Terraform**

1. **A mano o con un archivo.** Consola y `gcloud` contra un archivo que Terraform lee y crea. Infraestructura como código.
2. **Origen e historia.** HashiCorp (2012), Terraform 0.1 (2014), 1.0 (2021), cambio de licencia y OpenTofu (2023), IBM compra HashiCorp (2025). La extensión `.tf`, el lenguaje HCL y la extensión **HashiCorp Terraform** de VS Code.
3. **¿Por qué se llama Terraform?** Terraformar: dar forma a un planeta. Terraform da forma a un proyecto vacío.
4. **`main.tf`.** Una VM: `provider`, `resource` y sus atributos, comparada con `gcloud compute instances create`.
5. **Cuatro comandos.** `init`, `plan`, `apply` y `destroy`, con la salida de `terraform plan`.

**BigQuery ML**

1. **Revisión: de Cloud SQL a BigQuery.** La tabla `entregas` se exporta de Cloud SQL a un CSV en un bucket (`gcloud sql export csv`) y se carga en el conjunto de datos `pedidos_express` de BigQuery (`bq mk` y `bq load`). Cloud SQL sigue registrando; BigQuery es para analizar.
2. **Qué es.** Crear y usar un modelo con SQL: `CREATE MODEL` y `ML.PREDICT`.
3. **El caso más simple.** Pedidos Express predice los minutos de entrega según la distancia: una tabla de 6 filas y una regresión lineal.
4. **Crear y predecir.** El SQL de los dos pasos y la predicción para 10 km: 35.4 minutos (minutos ≈ 6.2 + 2.9 × km).
5. **¿Por qué sigue siendo útil?** Gemini para texto; un modelo simple para predecir números de tus tablas: más barato, más rápido y fácil de explicar.

**Agent Platform, AlloyDB y RAG**

1. **Agent Platform.** Gemini Enterprise Agent Platform, que antes se llamaba **Vertex AI** (cambió de nombre en abril de 2026): modelos listos, agentes y RAG Engine.
2. **AlloyDB.** PostgreSQL administrado con IA: busca por significado (vectores). Sirve para RAG.
3. **El problema.** Gemini no conoce tu tienda. RAG: recuperar y generar.
4. **Arquitectura simple.** Frontend (React), backend (Cloud Run), RAG Engine, Gemini y los `.md` en Cloud Storage.
5. **Una pregunta, paso a paso.** Los cinco pasos y el texto que recibe Gemini.

- [Diapositivas PDF](slides/build/S34.pdf)
- [Fuente editable LaTeX](slides/slides.tex)
- [Respuestas para el docente](respuestas.md)

## Distribución sugerida

| Bloque | Diapositivas | Minutos |
| --- | --- | ---: |
| Revisión: pruebas de red | 1–7 | 17 |
| Logro, saberes previos y utilidad | 8–10 | 6 |
| Teoría: Terraform | 11–16 | 18 |
| Teoría: BigQuery ML | 17–22 | 17 |
| Teoría: Agent Platform, AlloyDB y RAG | 23–28 | 17 |
| Cierre | 29–30 | 5 |

## Compilar

```bash
cd slides
latexmk -xelatex -interaction=nonstopmode -output-directory=build slides.tex
cp build/slides.pdf build/S34.pdf
```
