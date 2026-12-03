# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

> **Guía.** Los temas que necesitas saber antes de diseñar. Cada tema, con **dos fuentes independientes** como mínimo.

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Tecnologias de desarrollo | | | 03/12/2026 | |
| Tecnologias de desarrollo | | |  03/12/2026 | |
| Datos oficiales de obtención | Digital Extremes publica las tablas oficiales de probabilidades de obtención de objetos del juego | https://www.warframe.com/droptables |  03/12/2026 | leído |
| Información de objetos | Warframe wiki recopila información sobre armas, warframes, mods, recursos, enemigos y sus metodos de obtención | https://wiki.warframe.com/ |  03/12/2026 | leído |

## 2. Viabilidad técnica (CE 2b)

> **Guía.** Compara **dos alternativas o más** y decide.

| Criterio | Alternativa A: Aplicaion web | Alternativa B: App movil |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Si. Utiliza HTML5, CSS3, JavaScript y MySQL | No. Requiere aprender tecnologias de desarrollo movil. |
| Coste | Bajo. Se necesita alojamiento web y dominio si se publica | Alto. Puede necesitar publicacion en tiendas y ser adaptado a diferentes sistemas moviles. |
| ¿Cubre mis requisitos? | Si. Permite gestionar usuarios, inventarios, objetos, y builds desde el navegador | Si. Permite gestionar usuarios, inventarios, objetos, y builds desde la aplicaión |
| Principal riesgo | Dependencia de internet | Necesidad de mantener diferentes versiones para los diversos sistemas operativos moviles |

**Decisión y motivo:** Elijo la alternativa A, principalmente ya que esta planteada como una aplicacion web adaptable a casi todas las plataformas, además esta alternativa me permite hacer uso de los conocimientos del ciclo y me permitirá desarrollar todas las funcionalidades previstas con las tecnologias que seleccioné, además de una mayor comodidad del usuario ya que podrá acceder desde el navegador de casi cualquier plataforma con un navegador web sin realizar una instalación.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Usauarios| Registro, inicio y cierre de sesión, gestión de cuentas de usuario | RF-01 |
| Catálogo e información. | Catálogo de armas, warframes, mods y recursos junto a sus fuentes y probabilidades de obtención. | RF-02, RF-03 |
| Inventario y seguimiento | Gestión de objetos en posesión y seguimiento de objetos pendientes y recursos necesarios. | RF-04, RF-05 |
| Builds | Creación, almacenamiento, consulta y eliminación de configuraciones de equipamiento. | RF-06 |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01  Gestión de acceso a los usuarios.| Comprobar que se puede registrar una cuenta, iniciar  y cerrar sesión.|
| OBJ-02  Consultar el catálogo de objetos del juego.| Comprobar que aparecen las categorias de armas, Warframes, mods y recursos. |
| OBJ-03  Consultar las fuentes y probabilidades de obtención.| Consultar varios objetos y verificar que muestra su información de obtención. |
| OBJ-04  Gestionar el inventario personal.| Añadir, modificar y eliminar objetos y comprobar que los cambios se guardan. |
| OBJ-05  Realizar seguimiento de objetos pendientes.| Marcar un objeto como pendiente y comprobar que se muestran los recursos necesarios para conseguirlo. |
| OBJ-06  Crear y gestionar configuraciones de equipamiento.| Crear una build, guardarla, recuperarla y eliminarla. |
| OBJ-07  Garantizar la adaptación a diferentes dispositivos.| Comprobar funcionamiento en diferentes tipos de pantallas de diferentes dispositivos. |
| OBJ-08  Garantizar tiempos de respuesta adecuados.| Medir las consultas habituales y comprobar que responden en menos de 2 segundos en condiciones normales. |
| OBJ-09  Proteger las credenciales de los usuarios.| Verificar que las contraseñas se almacenan mediante funciones de hash seguras. |
| OBJ-10  Facilitar la navegación de la aplicación.| Comprobar que se accede a las funcionalidades principales en un máximo de 3 interacciones desde el menú principal. |
| OBJ-11  Garantizar la procedencia y actualización de la información| Comprobar que se muestra la fuente y la fecha de actualización cuando estén disponibles. |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Registro e inicio de sesión de usuarios. | Chat entre usuarios: requiere implementar comunicación en tiempo real lo cual aumenta la complejidad.|
| Catálogo de armas, warframes, mods y recursos. | Comercio entre jugadores: ya existen plataformas especializadas como Warframe Market. |
| Consulta de fuentes y probabilidades de obtención. | Compra y venta de objetos: no forma parte del objetivo de la aplicación. |
| Gestión manual del inventario personal. | Sincronización del inventario con la cuenta del juego: depende de integraciones y permisos externos no garantizados. |
| Seguimiento de objetos pendientes y recursos necesarios. | Aplición movil nativa: Mayor complejidad y uso de tecnologías no relacionadas al curso. |
| Creación y almacenamiento de builds.| Funciones sociales avanzadas: No son necesarias para la primera versión. |
| Acceso desde ordenadores, tablets, y moviless mediante navegador.| Monetización: Infringe las politicas de software de terceros |

## 5. Recursos (CE 2e)

> **Guía.** Todo lo que necesitas: personas, equipos, programas y servicios. Con cantidades.

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| [RELLENAR] | | | |

## 6. Presupuesto (CE 2f)

> **Guía.** Una fila por cada recurso del apartado 5, aunque cueste 0 €.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |
| **Total** | | | **[RELLENAR] €** | |

## 7. Financiación (CE 2g)

> **Guía.** Cuánto dinero hace falta para ponerlo en marcha y de dónde sale.

**Dinero necesario para empezar:** [RELLENAR] €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| [RELLENAR] | | |

## 8. Documentación de diseño (CE 2h)

> **Guía.** Tu apartado **8.1** ya lo tienes: no lo toques. Pega debajo solo desde el 8.2.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["Jugador de Warframe"]
    S["Tenno Helper<br/>Aplicación web"]
    W["Warframe Drop Tables<br/>Fuente oficial"]
    K["Warframe Wiki<br/>Fuente comunitaria"]

    U -->|"Consulta información y gestiona su cuenta, inventario y builds"| S
    S -->|"Muestra información y guarda los datos personales del usuario"| U
    S -->|"Consulta información sobre probabilidades de obtención"| W
    W -->|"Proporciona datos de obtención de objetos"| S
    S -->|"Consulta información sobre objetos y sus métodos de obtención"| K
    K -->|"Proporciona información del videojuego"| S
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

#### 8.2.2 Datos

```mermaid
erDiagram
    ENTIDAD_A ||--o{ ENTIDAD_B : "tiene"
    ENTIDAD_A {
        int id
        string nombre
    }
    ENTIDAD_B {
        int id
        date fecha
    }
```

**Cómo leerlo:** [RELLENAR]

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| [RELLENAR] | | | |

```mermaid
flowchart LR
    P1["[Pantalla 1]"] -->|"[botón o acción]"| P2["[Pantalla 2]"]
```

**Cómo leerlo:** [RELLENAR]

## 9. Calidad a controlar (CE 2i)

> **Guía.** Tres aspectos o más. El umbral es el mínimo que aceptas.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | [RELLENAR] | |
| Rendimiento | [RELLENAR] | |
| Seguridad | [RELLENAR] | |
