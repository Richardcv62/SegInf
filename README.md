# 🔐 Seguridad Informática — PWA Educativa `v7`

> Plataforma web progresiva (PWA) de apoyo a la asignatura **Seguridad Informática**  
> Licenciatura en Informática · 3er Año · Plan E · Curso 2025-2026  
> Universidad de Informática "Jesús Montané Oropesa" (UIJ)

📋 Descripción general

Aplicación web progresiva (PWA) de uso offline diseñada para apoyar el proceso de enseñanza-aprendizaje de la asignatura Seguridad Informática. Funciona directamente desde el navegador sin necesidad de instalación, puede guardarse en la pantalla de inicio del dispositivo móvil y opera sin conexión a Internet una vez cargada.

La aplicación integra en una sola herramienta el contenido teórico de las tres conferencias del programa, un banco de ejercicios interactivos de autoevaluación, un glosario de términos consultable, una biblioteca de materiales descargables en PDF y la documentación del marco legal cubano en materia de seguridad informática.

🎯 Datos académicos

| Campo | Valor |
|---|---|
| **Asignatura** | Seguridad Informática |
| **Año académico** | 3er Año, Grupo único |
| **Carrera** | Licenciatura en Informática |
| **Plan de estudios** | Plan E |
| **Institución** | UIJ "Jesús Montané Oropesa" |
| **Profesor** | Ricardo Castillo Valdés |
| **Curso** | 2025-2026 |
| **Versión de la app** | v7 |


🗂️ Programa de la asignatura cubierto

La aplicación cubre los tres temas del programa de la asignatura:

Tema 1 — La Seguridad Informática
- Introducción: definición y conceptos fundamentales
- El Sistema Informático y sus componentes
- La tríada CID: Confidencialidad, Integridad, Disponibilidad
- Vulnerabilidad, Amenaza, Riesgo e Impacto
- Seguridad Informática, SI y Ciberseguridad: diferencias
- Programas malignos: clasificación y ejemplos
- Análisis de Riesgos: proceso, factor y matriz de riesgo
- Controles de Seguridad: clasificación y tipos
- Seguridad Proactiva vs. Reactiva

Tema 2 — Políticas de Seguridad Informática
- Bases legales y marco normativo cubano
- Diferencias entre Decreto, Decreto-Ley y Ley
- Marco Legal Cubano de la Seguridad Informática
- Características de una buena Política de Seguridad
- Sistema de Gestión de la SI (SGSI)

Tema 3 — Plan de Seguridad Informática
- SGSI y el ciclo PDCA (Planificar-Hacer-Verificar-Actuar)
- Estructura del Plan de Seguridad (Res. 129/2019)
- Principios del diseño del PSI
- El docente de Informática y la Seguridad

📱 Módulos de la aplicación

🏠 Inicio
Panel principal con estadísticas globales (ejercicios resueltos, porcentaje de aciertos, puntos acumulados, racha máxima) y acceso rápido a todos los módulos. Indicador de modo offline.

📖 Teoría
27 tarjetas de teoría organizadas por tema y subtema, navegables con pestañas. Cada tarjeta contiene el desarrollo del concepto con ejemplos y relaciones entre términos. Búsqueda por palabras clave dentro del contenido teórico.

🎯 Ejercicios
Banco de **74 ejercicios** distribuidos en 4 temas de dificultad progresiva:
- Opción múltiple (47 ejercicios)
- Verdadero/Falso (11 ejercicios)
- Completar (15 ejercicios)
- Ordenamiento (1 ejercicio)

Cada sesión presenta ejercicios aleatorios del tema seleccionado. El sistema registra: ejercicios resueltos, porcentaje de aciertos, puntos acumulados y racha de respuestas correctas consecutivas. Retroalimentación inmediata con explicación de la respuesta correcta.

📚 Glosario
Glosario interactivo con los términos esenciales de la asignatura. Búsqueda en tiempo real por nombre del término o contenido de la definición.

📁 Biblioteca
11 documentos PDF descargables con filtros por categoría:

| Categoría | Documentos |
|---|---|
| **Conferencias** (4) | Conferencia 1 Tema 1, Conferencia 2 Tema 1, Conferencia Tema 2, Conferencia Tema 3 |
| **Guías** (1) | Guías de Estudio 1–5 |
| **Glosario** (1) | Glosario de Términos de Seguridad Informática |
| **Marco Legal** (5) | DL 370/2018, Decreto 360/2019, Res. 128 y 129/2019, DL 35/2021, Decreto 42/2021 + Res. 105/2021 |

Cada documento puede visualizarse directamente en la app o descargarse al dispositivo para uso offline.


⚖️ Marco Legal incluido

La biblioteca incluye los cinco documentos legales cubanos vigentes en materia de seguridad informática y telecomunicaciones:

1. **Decreto-Ley 370/2018** — Sobre la Informatización de la Sociedad Cubana
2. **Decreto 360/2019** — Sobre la Seguridad de las Tecnologías de la Información y la Comunicación
3. **Resoluciones 128 y 129/2019** — Regulaciones complementarias del sistema de seguridad de las TIC
4. **Decreto-Ley 35/2021** — Sobre las Telecomunicaciones, las TIC y el uso del espectro radioeléctrico
5. **Decreto 42/2021 + Resolución 105/2021** — Reglamento de la Ley de Telecomunicaciones y resoluciones regulatorias

🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 / CSS3 / JavaScript (vanilla) | Aplicación completa, sin frameworks |
| Web App Manifest | Instalación como PWA en dispositivos móviles |
| Service Worker | Funcionamiento offline y caché |
| Base64 | PDFs embebidos directamente en el HTML para funcionamiento offline total |
| Blob URL API | Visualización y descarga de PDFs desde el navegador |

📂 Estructura del repositorio

```
seguridad-informatica/
├── index.html          # Aplicación completa (329 KB, autocontenida)
├── manifest.json       # Manifiesto PWA
├── sw.js               # Service Worker para modo offline
├── icons/              # Iconos PWA en múltiples resoluciones
│   ├── icon-72x72.png
│   ├── icon-96x96.png
│   ├── icon-128x128.png
│   ├── icon-144x144.png
│   ├── icon-152x152.png
│   ├── icon-192x192.png
│   ├── icon-384x384.png
│   └── icon-512x512.png
└── README.md
```

Nota: Los PDFs de la biblioteca están embebidos en base64 dentro de `index.html`. No se necesitan archivos adicionales para que la app funcione completamente offline.

🚀 Despliegue

GitHub Pages
1. Subir todos los archivos a un repositorio público
2. Ir a **Settings → Pages**
3. Seleccionar rama `main`, carpeta `/ (root)`
4. Guardar — la app estará disponible en `https://usuario.github.io/seguridad-informatica/`

Netlify
1. Descomprimir el ZIP
2. Arrastrar la carpeta al panel de Netlify (netlify.com)
3. La app se publica en segundos con HTTPS automático

### Servidor local (para pruebas)
```bash
# Con Python
python -m http.server 8080
# Abrir: http://localhost:8080
```

📲 Instalación como app en Android

1. Abrir la URL en **Chrome para Android**
2. Chrome mostrará el banner *"Añadir a pantalla de inicio"* → tocar **Instalar**
3. Si no aparece: menú ⋮ → *"Añadir a pantalla de inicio"*
4. La app se instala con su propio ícono y funciona sin internet

🔒 Requisitos técnicos

- Navegador moderno con soporte a ES6+ (Chrome 60+, Firefox 55+, Safari 11+)
- HTTPS obligatorio para el Service Worker (GitHub Pages y Netlify lo proporcionan automáticamente)
- Sin dependencias externas — funciona completamente offline una vez cargada
- Compatible con dispositivos Android e iOS

📝 Historial de versiones

| Versión | Cambios principales |
|---|---|
| v1 | Primera versión con teoría y ejercicios básicos |
| v2 | Rediseño visual, banco de ejercicios ampliado |
| v3 | Glosario interactivo añadido |
| v4 | Biblioteca de PDFs con conferencias y guías |
| v5 | Versión estable consolidada — base de referencia |
| v6 | Intento de incorporar Marco Legal (bug en filtro Android — no publicada) |
| **v7** | ✅ Marco Legal incorporado con sistema de filtros robusto (índices numéricos). Versión actual estable. |

📄 Licencia y uso

Recurso educativo de libre uso para fines académicos.  
Desarrollado con fines docentes para la UIJ "Jesús Montané Oropesa".  
Los documentos del Marco Legal son documentos oficiales del Estado Cubano de dominio público.


*Generado con asistencia de Claude (Anthropic) · Marzo 2026*
