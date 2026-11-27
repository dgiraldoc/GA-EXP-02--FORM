# GA-EXP-02 · Coevaluación de exposiciones

**ISR-701 Aplicaciones Distribuidas · SPA 2026–2027**  
Universidad Técnica Estatal de Quevedo  
Estudiante: Diego José Giraldo Cagua

El informe reúne la coevaluación individual de los equipos observados, con una sección por equipo. Cada sección incluye la identificación de la exposición, los niveles y las evidencias por dimensión, el cálculo de la nota sugerida y la retroalimentación.

## Archivos de la entrega

- `informe.tex` — fuente LaTeX del informe.
- `informe.pdf` — informe compilado.
- `hojas_campo/` — fotografías de las hojas de campo, una por equipo evaluado.

## Compilación

Se necesita Git y una distribución LaTeX con `pdflatex`, como TeX Live o MiKTeX. La distribución debe incluir Latin Modern, Babel con soporte para español y los paquetes `geometry`, `array`, `booktabs` y `longtable`.

En una terminal, ejecuta:

```sh
git clone https://github.com/dgiraldoc/GA-EXP-02--FORM.git
cd GA-EXP-02--FORM
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

El archivo `informe.pdf` se genera en la raíz del repositorio. La segunda ejecución actualiza la información de paginación que utiliza LaTeX.

## Entrega en el SGA

Sube únicamente el PDF de una página con la carátula y la URL del repositorio público en una sola línea:

`https://github.com/dgiraldoc/GA-EXP-02--FORM`
