# GA-EXP-02-FORM · Coevaluación de exposiciones

Aplicaciones Distribuidas (ISR-701) · SPA 2026–2027

Estudiante: Calderón Saltos Joseph Alexander

## Compilación

Clona el repositorio y abre una terminal en la carpeta raíz. Con pdfLaTeX y los paquetes del documento instalados, ejecuta lo siguiente.

```sh
pdflatex -halt-on-error Plantilla_Coevaluacion_EXP.tex
pdflatex -halt-on-error Plantilla_Coevaluacion_EXP.tex
```

El resultado es `Plantilla_Coevaluacion_EXP.pdf`. También puedes subir el `.tex` a Overleaf, seleccionarlo como documento principal, compilar con pdfLaTeX y descargar el resultado con el nombre indicado.

## Hojas de campo

Agrega las fotos originales de tus hojas manuscritas a `hojas_campo/` con los nombres indicados en el informe.

## Antes de entregar

Completa los campos entre corchetes con tu hoja de campo y tu evaluación. Confirma la fecha, el tema oficial y los horarios. Compila después de guardar los cambios. El PDF de una página para el SGA se entrega por separado.

## Próxima sesión

Completa las secciones de GGHL y LMRT en el archivo principal con tus hojas de campo y agrega las fotos originales hojas_campo/GGHL.jpg y hojas_campo/LMRT.jpg.

En sesiones/proxima_sesion.tex, usa un bloque por cada equipo que efectivamente exponga, excepto tu equipo. Retira las líneas con los comandos \iffalse y \fi al completar tus datos y observaciones. Agrega las fotos originales con los mismos nombres que uses en el informe.

Incluye sesiones/proxima_sesion.tex al copiar o subir el proyecto a Overleaf y selecciona Plantilla_Coevaluacion_EXP.tex como documento principal. Después de compilar, abre el PDF y verifica que aparezcan todas las secciones ya completadas.
