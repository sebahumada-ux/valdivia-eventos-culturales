# Sistema de Gestión de Eventos Culturales de Valdivia

**Caso 11 · Gestión de Proyectos de Software · Duoc UC**  
Sebastián Ahumada y Agustín Fernández

[**Abrir el prototipo web**](https://sebahumada-ux.github.io/valdivia-eventos-culturales/#/inicio) · [Cartelera ciudadana](https://sebahumada-ux.github.io/valdivia-eventos-culturales/#/publico) · [Reportes](https://sebahumada-ux.github.io/valdivia-eventos-culturales/#/reportes)

El Área de Cultura de la Municipalidad de Valdivia necesita coordinar fechas, recintos, inscripciones y proveedores que hoy se registran por separado. El proyecto propone centralizar la programación de **20 eventos en 5 recintos**. Quedan fuera del alcance la transmisión audiovisual, la producción técnica avanzada y las aplicaciones móviles nativas.

> **Estado del proyecto**  
> Este repositorio contiene un prototipo académico de interfaz. Parte con 5 eventos ficticios y 5 recintos de ejemplo. Los cambios quedan en el navegador mediante `localStorage`. Usa solo datos ficticios. La aceptación municipal, el backend, la base de datos compartida, la autenticación y los pagos siguen pendientes.

## Recorrido de la demostración

1. En **Recintos**, consulta la capacidad y la disponibilidad de un espacio.
2. En **Eventos**, abre un evento o crea uno de prueba. Si eliges el mismo recinto, la misma fecha y un horario que se superpone con otro evento, el formulario muestra un aviso y evita guardar el conflicto.
3. En **Cartelera ciudadana**, abre una actividad con cupos e inscríbete con un alias y un correo ficticio, por ejemplo `demo@example.test`.
4. En **Inscripciones**, revisa el registro. En **Reportes**, compara inscritos y cupos por evento. Puedes exportar la tabla de eventos a Excel.
5. Para volver al estado inicial, usa **Reportes → Restablecer datos de demostración**. Al confirmar, se reemplazan los cambios locales del prototipo en ese navegador.

## Alcance de los cinco módulos

| Módulo | Qué permite probar la interfaz | Qué queda por desarrollar o validar |
| --- | --- | --- |
| Eventos | Crear, buscar, editar y eliminar eventos de prueba. Consultar la agenda y detectar horarios superpuestos. | Validación del solicitante, revisión por perfiles, publicación y registro del historial. |
| Recintos | Consultar capacidad y reservas de ejemplo. Validar los cupos al guardar un evento. | Disponibilidad compartida, equipamiento, restricciones y control de reservas simultáneas. |
| Inscripciones y entradas | Inscribirse, cancelar una inscripción y controlar cupos y duplicados locales. | Confirmación centralizada, emisión y validación de entradas, venta para eventos seleccionados. |
| Proveedores | Registrar, listar y eliminar proveedores ficticios. | Asignación por evento, revisión, contratos y seguimiento del cumplimiento. |
| Informes e indicadores | Consultar eventos por categoría, inscritos por evento y cupos. Exportar a Excel. | Asistencia efectiva, ingresos, satisfacción y cumplimiento con datos validados. |

La vista **Usuarios y roles** describe permisos propuestos. La ciudadanía consultaría la cartelera y solicitaría inscripciones. Cultura gestionaría los eventos y los recintos. TI municipal administraría cuentas, configuración y soporte. La interfaz permite revisar estas responsabilidades sin iniciar sesión.

## Arquitectura lógica propuesta · C4 V1.1

La solución distingue una vista pública y un panel interno. Ambos utilizarían una capa de aplicación para validar permisos y reglas de negocio antes de consultar o modificar los datos compartidos.

```mermaid
flowchart TD
    C["Ciudadanía"] --> V["Cartelera e inscripción"]
    A["Área de Cultura"] --> P["Panel interno"]
    T["TI municipal"] --> P
    V --> L["Reglas de negocio y permisos"]
    P --> L
    L --> E["Eventos"]
    L --> R["Recintos"]
    L --> I["Inscripciones y entradas"]
    L --> S["Proveedores"]
    L --> M["Informes"]
    E --> D[("Base de datos centralizada")]
    R --> D
    I --> D
    S --> D
    M --> D
```

**Flujo previsto para una inscripción.** La vista pública enviaría la solicitud a la aplicación. Esta comprobaría el estado del evento, la disponibilidad y la identidad del participante. La confirmación y la actualización del cupo deberían realizarse en una misma transacción para impedir que dos personas reciban el último cupo.

**Controles e integraciones.** Se proponen permisos por rol, registro de acciones, respaldos y recuperación. Cultura y TI deben acordar las reglas y el alcance de las conexiones con correo, portal institucional y pagos para eventos seleccionados.

## Modelo entidad-relación V2

El diseño pasó de **9 a 12 tablas**. La revisión agregó `CLIENTE`, `DIRECCION` y `EVENTO_REVISION`. Ahora se distingue a la organización que solicita un evento de la cuenta que lo crea y de la que registra una revisión. Los siguientes diagramas muestran las 16 relaciones propuestas.

### Solicitud, programación y revisión

```mermaid
erDiagram
    DIRECCION ||--o{ RECINTO : "ubica"
    RECINTO ||--o{ EVENTO : "alberga"
    CLIENTE ||--o{ EVENTO : "solicita"
    USUARIO ||--o{ EVENTO : "crea"
    ROL ||--o{ USUARIO : "define el perfil de"
    CLIENTE |o--o{ USUARIO : "agrupa"
    RECINTO |o--o{ USUARIO : "tiene asignado"
    EVENTO ||--o{ EVENTO_REVISION : "tiene historial"
    USUARIO ||--o{ EVENTO_REVISION : "registra"
```

| Tabla | Responsabilidad en el diseño |
| --- | --- |
| `DIRECCION` | Agrupa comuna, calle, número y complemento de la ubicación. |
| `RECINTO` | Referencia una dirección y contiene nombre, capacidad y estado. |
| `CLIENTE` | Identifica a la organización solicitante y su estado de actividad. |
| `ROL` | Define el nombre único del perfil de acceso. |
| `USUARIO` | Identifica la cuenta y su rol. Puede vincularse a un cliente o a un recinto. |
| `EVENTO` | Vincula al solicitante, al creador y al recinto. Registra inicio, término, cupo máximo y estado. |
| `EVENTO_REVISION` | Conserva actor, acción, fecha, estado anterior, estado resultante y motivo de la revisión. |

### Participantes, entradas y proveedores

```mermaid
erDiagram
    PARTICIPANTE ||--o{ INSCRIPCION : "realiza"
    EVENTO ||--o{ INSCRIPCION : "recibe"
    INSCRIPCION ||--o| ENTRADA : "puede generar"
    EVENTO ||--o{ EVENTO_PROVEEDOR : "requiere"
    PROVEEDOR ||--o{ EVENTO_PROVEEDOR : "presta servicio"
    USUARIO ||--o{ EVENTO_PROVEEDOR : "asigna"
    USUARIO |o--o{ EVENTO_PROVEEDOR : "revisa"
```

| Tabla | Responsabilidad en el diseño |
| --- | --- |
| `PARTICIPANTE` | Registra al asistente con correo normalizado único. |
| `INSCRIPCION` | Relaciona evento y participante, con fecha de registro y estado. La combinación `(id_evento, id_participante)` es única. |
| `ENTRADA` | Referencia una inscripción mediante una clave foránea única. Cada inscripción puede tener cero o una entrada, con código único y estado de validación. |
| `PROVEEDOR` | Contiene razón social, rubro y contacto. |
| `EVENTO_PROVEEDOR` | Resuelve la relación de muchos a muchos entre eventos y proveedores. Su clave primaria es `(id_evento, id_proveedor)`. Incluye servicio, responsable de asignación, revisor opcional y estado. |

La restricción única de inscripción evita duplicar a una persona en el mismo evento. El límite de cupos y los cruces de horario requieren controles adicionales. Estas tablas describen la base de datos prevista para una etapa posterior.

## Cómo ejecutar el prototipo

La interfaz está construida con HTML5, CSS3 y JavaScript. Funciona sin un proceso de compilación y guarda los datos de prueba en el navegador.

Abre la [demo en GitHub Pages](https://sebahumada-ux.github.io/valdivia-eventos-culturales/#/inicio) o ejecuta un servidor estático desde la carpeta del proyecto con Python 3.

```bash
git clone https://github.com/sebahumada-ux/valdivia-eventos-culturales.git
cd valdivia-eventos-culturales
python -m http.server 8000 --bind 127.0.0.1
```

Abre [la página local](http://127.0.0.1:8000/#/inicio). En Windows puedes sustituir `python` por `py`. Para exportar el Excel, el navegador necesita cargar SheetJS desde su CDN.

| Archivo | Contenido |
| --- | --- |
| [index.html](./index.html) | Estructura HTML, navegación, formularios modales y carga de SheetJS. |
| [styles.css](./styles.css) | Estilos y adaptación de la interfaz a distintos tamaños de pantalla. |
| [app.js](./app.js) | Datos de demostración, vistas, validaciones, almacenamiento y reportes. |

## Reglas que se pueden revisar en el código

| Función de `app.js` | Qué comprueba o registra |
| --- | --- |
| `saveEvent()` | Comprueba que el término sea posterior al inicio, que los cupos respeten la capacidad y las inscripciones existentes, y que los horarios del mismo recinto y día no se superpongan. |
| `saveRegistration()` | Revisa cupos y evita repetir el mismo correo en un evento tras quitar espacios externos y convertirlo a minúsculas. |
| `load()` y `save()` | Leen y guardan datos en el navegador. Dos dispositivos mantienen registros independientes. |
| `reportsHTML()` y `exportCsv()` | Calculan estadísticas de demostración y generan el archivo `valdivia_eventos_demostracion.xlsx` con SheetJS. |

## Gestión y continuidad

**Aportes del equipo.** Sebastián Ahumada trabajó en la arquitectura, el modelo entidad-relación, el prototipo y los indicadores de gestión. Agustín Fernández trabajó en la planificación, las estrategias, los cambios, la asignación de recursos y el cierre.

El equipo combinó una línea base de alcance, cronograma y presupuesto con revisiones iterativas del prototipo y del modelo de datos. La arquitectura C4 V1.1, el modelo ER V2 y el prototipo web V4 son los tres diseños documentados en el cierre parcial.

Los indicadores de gestión del proyecto se calculan por separado de los reportes de participación del prototipo. El seguimiento compara valor planificado (PV), valor ganado (EV) y costo acumulado (AC) para el mismo período y alcance. El costo restante estimado se calcula con **ETC = EAC − AC** y la variación prevista al cierre con **VAC = BAC − EAC**, donde BAC es el presupuesto base y EAC el costo final estimado. El escenario del 13 de diciembre de 2026 es una simulación académica.

La propuesta de continuidad prioriza **Eventos y Recintos**. Antes de construir, Cultura debe validar cupos, horarios y permisos, TI debe revisar el diseño y el patrocinador debe confirmar recursos y autorización. Un piloto permitiría comprobar conflictos de horario, inscripciones simultáneas y permisos con una base compartida.
