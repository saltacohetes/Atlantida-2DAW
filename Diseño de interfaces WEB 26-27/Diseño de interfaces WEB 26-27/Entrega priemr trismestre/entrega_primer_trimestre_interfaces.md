# Desk Research - Asociación de Miniaturas Classic Hobby (Granada)

El *desk research* que vamos a hacer será para la web que haremos para la asociación de miniaturas **Classic Hobby** de Granada.

Investigaremos los siguientes parámetros en el *Desk Research*. Las siguientes webs son las que vamos a usar como referencia:
* https://paintforge.es/pintura-profesional/
* https://alcazabadejuegos.es/
* https://dragondemadera.com/club

---

## Patrones de diseño

Este tipo de webs no comparte un patrón de diseño al uso, ya que no priorizan ventas, sino el patrocinio y difusión de actividades dentro del club.

![Cabecera web Dragón de Madera](ruta/a/imagen_dragon_madera.png)
![Cabecera web PaintForge](ruta/a/imagen_paintforge.png)
![Cabecera web La Alcazaba](ruta/a/imagen_alcazaba.png)

Aun así, comparten algún desplegable para eventos, un blog u horarios y tareas del club, aunque no es una estructura fija entre las distintas webs.

Nosotros probablemente usaremos un modal tipo barra para hacer unos desplegables más sencillos:

`| Blog ▾ | Miniaturas ▾ | Proyectos ▾ | Eventos ▾ | Actividades ▾ | FAQ ▾ | ETC ▾ |`

---

## Análisis de competencia

Como tal, ninguna de las analizadas es una asociación exclusiva de pintura de miniaturas; ofrecen cursos de pago que no entran en la mensualidad del club o tienda.

Nosotros podemos actuar en base a esto, ya que, como asociación, nuestro único interés económico es mantener el local y las pinturas para que la gente pueda venir y aprender. Una posible alianza con las demás asociaciones podría ser algo beneficioso, aunque debemos consultar al cliente si esto le interesa.

---

## Review Mining

No hay *reviews* públicas como tal, pero tras un pequeño estudio preguntando a clientes de algunas de las tiendas sabemos que las plazas de los cursos de pintura son mínimas y no van incluidas en la mensualidad, por lo que nosotros podemos ganar terreno desde ahí.

También debemos construir relaciones con las demás tiendas, ya que podemos organizar publicidad cruzada entre nosotros: es posible que gente se confunda y venga a probar si se puede jugar en nuestro local pese a que solo seamos de pintura. En este tipo de casos podemos indicar que se juega en tal tienda, lo cual puede crear una relación simbiótica entre jugar en un local y pintar en otro.

---

## Task Matrix

| TAREAS | USUARIO | Administradores | SysAdmin | INVITADO |
| :--- | :---: | :---: | :---: | :---: |
| Iniciar sesión | H | M | L | - |
| Crear cuenta | L | L | L | M |
| Ver su perfil | H | L | L | - |
| Añadir eventos | - | H | H | - |
| Inscribirse en eventos | H | L | L | - |
| Ver el calendario | H | M | M | H |
| Crear post | - | M | H | - |
| Idioma | L | L | L | L |
| Gestionar post | - | M | H | - |
| Comentar en post | H | M | H | - |
| Añadir imágenes | H | - | - | - |
| Ver post | H | H | L | H |
| Gestionar usuarios | L | L | H | - |
| Administrar web | L | L | H | - |
| Crear grupo | H | L | L | - |
| Gestionar grupo | L | H | H | - |
| Chat | H | L | L | - |

*(Leyenda: **H** = Alta prioridad/frecuencia, **M** = Media, **L** = Baja, **-** = Sin acceso)*

---

## Sitemap

```text
INICIO
│
├── Acceso (Invitado)
│   ├── Iniciar sesión
│   └── Crear cuenta
│
├── Mi perfil (Usuario+)
│   ├── Ver / editar perfil
│   ├── Mis inscripciones a eventos
│   └── Mis grupos
│
├── Blog ▾
│   ├── Listado de posts
│   ├── Ver post
│   │   └── Comentarios (Usuario+)
│   ├── Crear post (Admin, SysAdmin)
│   └── Gestionar posts (Admin, SysAdmin)
│       └── Añadir imágenes
│
├── Miniaturas ▾
│   ├── Galería / categorías
│   └── Detalle de miniatura
│
├── Proyectos ▾
│   ├── Listado de proyectos
│   └── Detalle de proyecto
│
├── Eventos ▾
│   ├── Calendario
│   ├── Detalle de evento
│   │   └── Inscribirse (Usuario+)
│   └── Añadir / gestionar eventos (Admin, SysAdmin)
│
├── Actividades ▾
│   ├── Listado de actividades
│   └── Detalle de actividad
│
├── Grupos (Usuario+)
│   ├── Listado de grupos
│   ├── Crear grupo
│   ├── Gestionar grupo
│   └── Chat (Usuario+)
│
├── FAQ ▾
│   └── Preguntas por categorías
│
├── ETC ▾
│   └── Contacto, Sobre nosotros, Legal (aviso legal, privacidad, cookies)
│
└── Administración (SysAdmin; Admin parcial)
    ├── Gestionar usuarios
    ├── Administrar web
    └── Moderación de posts y comentarios
```

![Diagrama visual del Sitemap](ruta/a/sitemap_visual.png)

---

## Labelling

| Label | Scope Note |
| :--- | :--- |
| **Inicio** | Página de inicio del sitio web. Contiene los elementos comunes a las demás páginas (header, menú, footer) y da acceso a todas las secciones. |
| **Selector de idioma** | Botón global, presente en todas las páginas, que permite cambiar el idioma del sitio. |
| **Acceso** | Sección visible para usuarios no registrados que agrupa las opciones para entrar o registrarse en la web. |
| **Iniciar sesión** | Formulario que permite al usuario acceder a su cuenta con sus credenciales. |
| **Crear cuenta** | Formulario que permite a un invitado registrarse como nuevo usuario. |
| **Recuperar contraseña** | Enlace que permite restablecer la contraseña mediante el correo electrónico asociado a la cuenta. |
| **Mi perfil** | Botón que permite al usuario registrado acceder a su información personal y a su actividad en la web. |
| **Ver / editar perfil** | Página que muestra los datos del usuario y permite modificarlos. |
| **Mis inscripciones a eventos** | Listado de los eventos en los que el usuario se ha inscrito, con opción de consultar o cancelar la inscripción. |
| **Mis grupos** | Listado de los grupos a los que pertenece el usuario o que ha creado. |
| **Blog** | Sección con las publicaciones y noticias de la comunidad. |
| **Listado de posts** | Página que muestra todas las entradas del blog ordenadas por fecha. |
| **Ver post** | Página de detalle que muestra el contenido completo de una entrada del blog. |
| **Comentar en post** | Función que permite a los usuarios registrados dejar comentarios en una entrada. |
| **Crear post** | Herramienta que permite a los administradores redactar y publicar una nueva entrada. |
| **Gestionar posts** | Panel que permite a los administradores editar, ocultar o eliminar entradas existentes. |
| **Añadir imágenes** | Función del editor que permite a los administradores subir imágenes a una entrada. |
| **Miniaturas** | Sección que muestra la galería de miniaturas de la comunidad. |
| **Galería / categorías** | Página que muestra las miniaturas organizadas y filtrables por categoría. |
| **Detalle de miniatura** | Página con las imágenes y la información completa de una miniatura concreta. |
| **Proyectos** | Sección que recoge los proyectos desarrollados por la comunidad. |
| **Listado de proyectos** | Página que muestra todos los proyectos disponibles. |
| **Detalle de proyecto** | Página con la descripción, imágenes e información completa de un proyecto. |
| **Eventos** | Sección con los eventos programados con fecha concreta. |
| **Calendario** | Vista en formato calendario de todos los eventos próximos y pasados. |
| **Detalle de evento** | Página con la información completa de un evento: fecha, lugar, descripción y plazas. |
| **Inscribirse en eventos** | Botón que permite a un usuario registrado apuntarse a un evento. |
| **Añadir / gestionar eventos** | Herramienta que permite a los administradores crear, editar o eliminar eventos. |
| **Actividades** | Sección con las actividades periódicas o permanentes que ofrece la comunidad. |
| **Listado de actividades** | Página que muestra todas las actividades disponibles. |
| **Detalle de actividad** | Página con la información completa de una actividad concreta. |
| **Grupos** | Sección que permite a los usuarios registrados consultar, crear y gestionar grupos. |
| **Listado de grupos** | Página que muestra los grupos existentes a los que el usuario puede unirse. |
| **Crear grupo** | Formulario que permite a un usuario registrado crear un nuevo grupo. |
| **Gestionar grupo** | Panel que permite al creador de un grupo editar su información y administrar a sus miembros. |
| **Chat** | Servicio de mensajería en tiempo real entre usuarios registrados. |
| **FAQ** | Sección de preguntas frecuentes sobre el funcionamiento de la web y la comunidad. |
| **Preguntas por categoría** | Página que agrupa las preguntas frecuentes según su temática. |
| **ETC** | Menú que agrupa la información corporativa y legal del sitio. |
| **Contacto** | Página con un formulario y los datos para comunicarse con los responsables de la web. |
| **Sobre nosotros** | Página que presenta la comunidad, su historia y sus objetivos. |
| **Aviso legal** | Página con la información legal sobre la titularidad y las condiciones de uso del sitio. |
| **Privacidad y cookies** | Página que informa sobre el tratamiento de datos personales y el uso de cookies. |
| **Administración** | Panel restringido a administradores para gestionar el funcionamiento de la web. |
| **Gestionar usuarios** | Herramienta que permite consultar, editar, bloquear o eliminar cuentas de usuario y asignar roles. |
| **Administrar web** | Herramienta que permite configurar los contenidos y ajustes generales del sitio. |
| **Moderación de posts y comentarios** | Herramienta que permite revisar, aprobar o eliminar publicaciones y comentarios que incumplan las normas. |

---

## Diseño Lo-Fi (Wireframes)

* **Página de Inicio (Vista 1 - Banner, Artistas, Calendario y Eventos):**
  ![Wireframe Inicio 1](ruta/a/lofi_inicio_1.png)
* **Página de Inicio (Vista 2 - Navegación, Ubicación y Quiénes somos):**
  ![Wireframe Inicio 2](ruta/a/lofi_inicio_2.png)
* **Sección Blog y Chat en vivo:**
  ![Wireframe Blog](ruta/a/lofi_blog.png)
* **Vista de Calendario:**
  ![Wireframe Calendario](ruta/a/lofi_calendario.png)
* **Perfil de Usuario:**
  ![Wireframe Perfil](ruta/a/lofi_perfil.png)
* **Formulario de Registro:**
  ![Wireframe Registro](ruta/a/lofi_registro.png)

---

## Branding y Logotipo

### Logotipo
![Logotipo ACME Garnata Granada](ruta/a/logotipo.png)

### Paleta de colores
![Muestra de Paleta de Colores](ruta/a/paleta_colores.png)

### Placeholder de la paleta de colores para visualizar en una web
![Mockup Web Paleta de Colores](ruta/a/mockup_paleta.png)

| Color | Código HEX | Aplicación en la web |
| :--- | :---: | :--- |
| **Negro profundo** | `#0B0B0B` | Fondo principal |
| **Gris carbón** | `#1F1F1F` | Menús y tarjetas |
| **Gris metal** | `#6B6B6B` | Textos secundarios |
| **Blanco hueso** | `#F2F2F2` | Textos principales |
| **Rojo Carnatia** | `#B42318` | Botones y llamadas a la acción |
| **Rojo intenso** | `#E63946` | Hover y elementos destacados |
| **Azul grisáceo** | `#2A2F36` | Elementos de interfaz |
| **Oro envejecido** | `#D4A017` | Detalles especiales |

---

## Diseño Defensivo

* **Página de Error 404 personalizada:**
  ![Wireframe Error 404](ruta/a/defensivo_404.png)
* **Validación de errores en Login:**
  ![Wireframe Error Login](ruta/a/defensivo_login.png)
* **Control de acceso denegado en tablero:**
  ![Wireframe Acceso Denegado](ruta/a/defensivo_acceso.png)