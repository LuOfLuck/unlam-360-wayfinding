# UNLaM 360 - Sistema de Orientación Estudiantil e Interactivo

UNLaM 360 es una plataforma web interactiva diseñada para cartografiar la Universidad Nacional de La Matanza. El sistema permite a los usuarios —especialmente a los nuevos ingresantes— recorrer de forma virtual el establecimiento, localizar aulas y encontrar puntos comunes de interés mediante rutas optimizadas.

---

## Idea Principal del Proyecto

El objetivo es solucionar la desorientación espacial dentro del campus mediante una Web App liviana. Los usuarios podrán buscar un aula o espacio específico y el sistema los guiará visualmente a través de un recorrido interactivo de imágenes 360°, indicándoles exactamente qué camino tomar desde su posición actual.

---

## Beneficios del Proyecto 

### Para el Centro de Estudiantes LFU
* **Impacto Político y Gestión:** Una herramienta tangible de alto valor para campañas y bienvenida de nuevos estudiantes.
* **Espacio Publicitario:** La interfaz permite la colocación de banners informativos o publicidad universitaria en puntos estratégicos del recorrido virtual.
* **Identidad:** El proyecto se presentará bajo la firma de gestión del Centro de Estudiantes.

### Para la Universidad (UNLaM)
* **Transformación Digital:** Eleva la calidad universitaria digital y moderniza la presentación institucional del establecimiento hacia el exterior.
* **Inclusión:** Facilita la adaptación de los alumnos del curso de ingreso, reduciendo la fricción en sus primeros días.

### Para el Desarrollador (Lucas Guerrero)
* **Validación Profesional:** Implementación de un sistema real con tráfico y usuarios activos para robustecer el perfil profesional (Portafolio).
* **I+D (Investigación y Desarrollo):** Poner a prueba y optimizar una arquitectura de software diseñada para el manejo eficiente de entornos 360°.

---

## Arquitectura y Lógica Técnica

### Modelado por Grafos
La universidad se mapea internamente como un **grafo dirigido/no dirigido**:
* **Nodos:** Cada nodo representa una posición física y está asociado a una imagen 360°.
* **Aristas (Caminos):** Conectan un nodo con otro, permitiendo la navegación.
* **Algoritmia de Enrutamiento:** El sistema utiliza algoritmos de búsqueda de caminos (Dijkstra/A*) sobre el grafo para calcular la ruta más corta y eficiente entre el punto de origen del alumno y el aula de destino.

### Optimización de Carga y Rendimiento
Para garantizar una experiencia fluida incluso con datos móviles:
* **Formato de Imagen:** Todas las capturas se procesan y convierten al formato `.webp`, maximizando la compresión sin perder la fidelidad necesaria para el visor.
* **Carga Predictiva y Estrategia de Caché:**
  * Al situarse en un nodo, el sistema realiza la precarga (*prefetch*) de los **nodos hermanos** (vecinos directos) para asegurar transiciones inmediatas de ~1.5 segundos.
  * Si el usuario está ejecutando una ruta guiada, el sistema pre-carga exclusivamente los nodos que componen el camino óptimo.
* **Gestión de Memoria Activa:** La aplicación destruye de la memoria de manera dinámica los nodos que dejan de cumplir las condiciones de "hermano" o "parte de la ruta activa", evitando fugas de memoria y manteniendo la app ligera.

### Stack Tecnológico
* **Frontend:** HTML5, CSS3, JavaScript, React.
* **Visor 360:** Pannellum.js (librería ligera basada en WebGL).
* **Backend / Almacenamiento:** Node.js o Supabase (BaaS).

---

## Extras y Analítica de Datos (Módulo de Hosting)
Si el sistema cuenta con respaldo de base de datos activa, es capaz de recopilar métricas críticas de uso:
* Identificación de las **aulas y espacios más buscados**.
* Picos de alta demanda de tráfico según la época del año (ej. Curso de Ingreso, inicios de cuatrimestre).
* Detección de **puntos de congestión** o recorridos que resultan más largos y confusos para los estudiantes.

---

## Costos de Desarrollo y Viabilidad del Hosting

* **Desarrollo:** **Gratuito**. Se ejecuta como un proyecto de práctica universitaria y desarrollo profesional.
* **Costos de Infraestructura (Hosting/Servidor):** A cargo de la universidad o el centro.

### Plan de Contingencia (Hosting Omitido)
En caso de que la institución no pueda o no desee cubrir los costos de infraestructura de base de datos, el proyecto se desplegará en un **plataforma estática gratuita** (ej. Vercel / Netlify):
* **Modificación:** Se omitirá temporalmente el módulo de analítica de datos (métricas de búsqueda).
* **Alcance Permanente:** Se mantendrá el 100% de la funcionalidad del recorrido virtual, buscador de aulas y optimización de rutas, quedando el sistema listo para escalar a una base de datos en el futuro.

---

## Tequerimientos y Pedidos Formales

Para la ejecución exitosa de la Fase de Relevamiento se solicita a las autoridades correspondientes:
1. **Permisos de Captura:** Autorización formal para tomar fotografías en los espacios comunes, pasillos y departamentos de la universidad.
2. **Equipamiento Técnico:** Acceso al equipo de fotografía 360° disponible en la universidad (Departamento de Medios / Sistemas) para garantizar la máxima calidad de imagen.
