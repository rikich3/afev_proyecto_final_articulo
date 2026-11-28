# Alcance de las dos partes

- Parte 1. Especificación Event-B y pruebas Rodin para una faja, una zona y dos
  operarios. Event-B es el lenguaje de especificación formal del trabajo.
- Parte 2. Model Checking con NuSMV 2.6.0, una de las herramientas admitidas
  por la consigna. Cubre un modelo de estados del comportamiento nominal con
  tres propiedades de seguridad, dos de alcanzabilidad y controles negativos.
  El [modelo y los logs](../../modelo/nusmv/README.md) conservan los resultados
  y hashes reproducibles. Esta evidencia técnica no se adjunta al artículo.
- Demostración de la planta. El artículo incorpora una captura y una tabla
  breve. El repositorio conserva escena, código, datos y reproducción.
- La presentación queda fuera de esta entrega. La [carpeta pública del video](https://drive.google.com/drive/folders/13ZNCSCxpw_CGTOw7t7MFVxj0Lq4FqwKS) ya está creada; la grabación se añadirá cuando esté disponible.

La [matriz](trazabilidad.csv) enlaza requisitos, fenómenos simulados,
elementos de Event-B y propiedades aplicables de NuSMV. La
[correspondencia con Python](../diseno/correspondencia.csv) describe guardas
y confirmaciones cubiertas por pruebas. El artículo distingue prueba
formal, análisis finito y observaciones de simulación.

El reinicio ensayado cambia la sesión del supervisor y revoca el mando, con
la escena activa. La persistencia ante un corte total del equipo y el
refinamiento formal del código quedan fuera del experimento.
