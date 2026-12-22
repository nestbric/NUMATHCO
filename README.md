# NUMATHCO — Prototipo World / Hybrid V3

Esta versión reúne una primera experiencia de NUMATHCO organizada como un mundo de exploración matemática. Sustituye la navegación plana por un mapa de universos y una aventura guiada por fases, sin convertir la experiencia en un chatbot.

## Estructura

```text
NUMATHCO/
├── index.html
├── README.md
├── css/
│   └── main.css
├── js/
│   └── app.js
└── data/
    └── adventures/
        └── enclos-du-roi.json
```

## Qué incorpora esta versión

- **World:** portada con mapa visual y cinco territorios: Geoverse, Metriverse, AleatoriaVerse, NumeriaVerse y VariacionVerse.
- **Hybrid:** recorrido por fases con navegación secuencial, preguntas de reflexión, pista opcional y espacios de respuesta.
- **Aventura basada en datos:** `app.js` carga la aventura desde `data/adventures/enclos-du-roi.json` mediante `fetch`.
- **Motor heurístico inicial:** análisis, exploración, verificación y creación.
- **Taller creativo:** elección de una chispa narrativa, operación de transformación, formulación y revisión orientativa de un problema.
- **Cuaderno local:** conserva creaciones y anotaciones mediante `localStorage` del navegador.
- **Diseño adaptable:** navegación responsive para ordenador, tableta y móvil.

## Publicación en GitHub Pages

1. Descarga y descomprime el ZIP.
2. En el repositorio NUMATHCO, sube el contenido de la carpeta `NUMATHCO_V3` a la **raíz** del repositorio.
3. Acepta la sustitución de `index.html`, `README.md` y de las carpetas `css`, `js` y `data` cuando GitHub lo solicite.
4. En `Settings → Pages`, usa `Deploy from a branch`, rama `main` y carpeta `/(root)`.
5. Espera el despliegue y recarga la web con `Ctrl + F5`.

No subas la carpeta `NUMATHCO_V3` como una carpeta contenedora. En la raíz del repositorio deben quedar directamente `index.html`, `README.md`, `css`, `js` y `data`.

## Alcance y límites

Es un prototipo frontend. No incorpora todavía una API de IA, backend, autenticación, perfiles reales, colaboración en tiempo real ni base de datos remota. El cuaderno usa almacenamiento local del navegador y no sincroniza datos entre dispositivos. El sistema de pistas es contenido pedagógico predefinido, no una IA generativa. La validación matemática de la aventura se mantiene como apoyo a la exploración: el estudiante debe justificar por qué una solución es máxima.

## Prueba rápida

- Abre la portada y entra en la aventura.
- Completa las fases de análisis, exploración, verificación y creación.
- En exploración prueba parejas de lados que sumen 11, por ejemplo 5 y 6.
- Abre el taller, redacta un problema con una pregunta explícita y guárdalo.
- Abre «Mi cuaderno» y comprueba que aparecen las anotaciones y creaciones.

**Nota técnica:** para que la carga del JSON funcione, la página debe abrirse desde GitHub Pages o desde un servidor local. Abrir `index.html` directamente como archivo `file://` puede bloquear `fetch` en algunos navegadores.
