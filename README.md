# Proyecto-Web-Ejemplo

Proyecto web sencillo con HTML y CSS, creado para practicar Git y GitHub: ramas, pull requests y resolución de conflictos.

## Cómo clonar y ejecutar

1. Clona el repositorio con `git clone https://github.com/47055314-lang/Proyecto-Web-Ejemplo.git`
2. Entra a la carpeta con `cd Proyecto-Web-Ejemplo`
3. Abre `index.html` en tu navegador (doble clic, o con la extensión Live Server de VS Code). No necesita instalar nada más.

## Estructura

- `index.html`: estructura de la página.
- `style.css`: estilos de la página.

## Ramas

- `main`: rama principal y estable. Contiene el proyecto con los estilos ya integrados.
- `feature-mejora-estilo`: rama de trabajo donde se mejoró el diseño (color de fondo, tipografía y espaciado). Se integró en `main` mediante el pull request #1.

## Conflicto de merge

Se editó la misma línea de `style.css` (`font-family` y `background-color` del `body`) en `main` y en `feature-mejora-estilo`. Al fusionar, Git avisó del conflicto. Se resolvió conservando la versión de la rama de estilo (Georgia y `#f4f6f8`) y se registró con el commit "Resuelve conflicto de merge en style.css".