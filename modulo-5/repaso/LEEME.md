# Módulo 5 · La planilla heredada (repaso integrador)

Recurso educativo abierto del curso Calc Básico (EdeG, Udelar). Felipe Machado, CC BY-SA 4.0.

Un solo `index.html` sin dependencias en ejecución. La persona hereda una planilla de asistencia con 10 problemas (3 del Módulo 1, 2 del 2, 2 del 3 y 3 del 4), lee lo que reportaron, señala dónde está cada problema y lo arregla. Al final, un informe por módulo indica qué repasar. El avance se guarda en el navegador (`localStorage`, clave `calc-m5-planilla-heredada-v1`).

## Qué tiene adentro
- Mini planilla con motor de fórmulas en español (separador `;`): SUMA, PROMEDIO, MAX, MIN, CONTAR, REDONDEAR, CONCATENAR, IZQUIERDA, HOY, AÑO, operadores `+ - * / &` y `%`, referencias relativas y absolutas, errores como Calc (#¡DIV/0!, #¡VALOR!, #¿NOMBRE?).
- Escribir en la celda (Enter, Tab, F2, Esc, doble clic, doble toque), selección de rangos, cuadradito de relleno (series y copia de fórmulas), Ctrl+D, Ctrl+B, ancho de columna arrastrando o con ancho óptimo, formato condicional, cambiar nombre de hoja, ### cuando no entra un número.
- Diseño: azul pizarra del curso, verde solo para "resuelto", ocre para "problema"; tipografía Source Serif 4 en títulos; modo oscuro; transiciones de vista y animaciones que se apagan con "reducir movimiento".

## Herramientas incorporadas
- **Source Serif 4** (Adobe, licencia SIL OFL 1.1), recortada a caracteres latinos con `pyftsubset` (fonttools) y alojada en `fuente/` junto a su licencia. No se carga nada de servidores externos.
- **Playwright + axe-core** solo para las pruebas (carpeta `recorrido-m5-prueba/`, fuera del sitio): `npm install` y `CHROMIUM_PATH=/usr/bin/google-chrome NODE_PATH=$(npm root -g) node prueba.js http://localhost:8077/modulo-5/repaso/index.html` con un servidor local (`npx http-server -p 8077` en `curso-calc-basico/`). Resultado al 10/12/2026: 34/34.
