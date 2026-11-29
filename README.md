# FORM-IC-01 - Investigacion individual (Agoda, EDA)

Estudiante: John Jairo Silva Triviño - Aplicaciones Distribuidas (ISR-701), paralelo A.

## Compilacion
- Compilador: `pdflatex` con `biber` (paquete `biblatex`, estilo IEEE).
- Archivo principal: `main.tex` (bibliografia en `referencias.bib`).
- Orden de comandos:
```
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```
- Dependencias: distribucion TeX Live o MiKTeX con `babel`, `biblatex`, `biber`, `graphicx`.

## Contenido
- `main.tex`, `referencias.bib`, `capturas/`, `main.pdf` (PDF compilado).
