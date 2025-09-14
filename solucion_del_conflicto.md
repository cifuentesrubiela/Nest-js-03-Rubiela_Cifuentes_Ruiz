# Resolución de Conflicto en Git

## 1. Ramas que chocaron
- **main**
- **conflicto**

## 2. Cómo era el conflicto
Ambas ramas modificaron el mismo archivo:  
`src/controllers/user.controller.js`

El contenido quedó así como se muestra en la captura del conflicto en el PDF que adjunto.

Esto significa que Git no sabía cuál de los cambios mantener, porque los dos fueron hechos en la misma línea del archivo.

## 3. Cómo lo resolví?

-Abrí el archivo y eliminé el commit de la rama conflicto y deje la del main.

Hice git add src/controllers/user.controller.js.

Finalmente ejecuté git commit -m "chore: Resuelvo conflicto en user.controller.js".
Con esto el conflicto quedó resuelto y el merge fue exitoso.