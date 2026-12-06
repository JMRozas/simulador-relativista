# Simulador relativista

Relatividad especial y general calculadas en el navegador: aberración y Doppler a velocidades extremas, la rotación de Terrell, geodésicas de luz, la caída hacia un agujero negro (de Schwarzschild o de Kerr) y la fusión de dos agujeros negros con sus ondas gravitacionales. Funciona en el móvil y en el ordenador.

Tiene cinco secciones:

- **Viaje interestelar:** viaje con aceleración constante por un cielo real (Hipparcos + Gaia) hasta estrellas, cúmulos y nebulosas.
- **Objetos veloces:** cómo se ven un cubo, una esfera, un tren, una regla o una rueda a velocidades relativistas, también girando (la rueda puede rodar sin deslizar).
- **Luz y órbitas:** geodésicas de la luz, ondas y órbitas alrededor de un agujero negro, con o sin rotación (Kerr).
- **Agujero negro:** la vista desde fuera, la caída y el interior, con o sin rotación (Kerr).
- **Ondas gravitacionales:** la fusión de dos agujeros negros de seis eventos destacados del catálogo GWTC o con parámetros propios, con su sonido, la forma de onda, la frecuencia, el efecto lente, los rayos de luz y la malla del espacio.

## Cómo usarlo

Abre la página publicada en GitHub Pages. No hace falta instalar nada.

Para ejecutarlo en tu ordenador, sirve la carpeta con un servidor local, porque el navegador no permite leer `datos/` al abrir `index.html` con doble clic:

```
python -m http.server
```

Después, abre `http://localhost:8000`.

## Archivos

- `index.html`: el simulador completo.
- `datos/estrellas.b64.txt`: catálogo de estrellas en binario (float32) codificado en Base64.
- `datos/estrellas.json`: nombres, líneas de constelaciones y datos de las nebulosas.