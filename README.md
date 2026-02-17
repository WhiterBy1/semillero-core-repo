# Estructura Preliminar

## Estructura Organizacional

**Grupos del Semillero:**

1. **Data Processing**: Limpieza, preparación y análisis de datos
2. **Infraestructura & Servidores**: DevOps, APIs, despliegue, cloud
3. **Desarrollo (SYS)**: Frontend, backend, aplicaciones web/móvil
4. **ML & Docencia**: Investigación, estado del arte, enseñanza

Cada grupo tiene:

- 1 líder/coordinador
- Múltiples miembros (entre 3-8 personas por grupo)
- Responsabilidades específicas
- Dependencias con otros grupos

## Proyectos Actuales

1. **Reconstrucción 3D de objetos microscópicos** usando Deep Learning
2. **Plataforma web para bases de datos moleculares** limpias y optimizadas
3. **Sistema QSAR** para predicción de actividad antiinflamatoria

## Requisitos Funcionales Principales

### 1. Gestión de Usuarios y Grupos

- Registro de miembros del semillero
- Asignación a grupos específicos
- Roles: Admin, Líder de Grupo, Miembro

### 2. Gestión de Proyectos

- Crear proyectos de investigación
- Título, descripción, objetivos, fecha inicio/fin
- Estado del proyecto (Planificación, En Desarrollo, Pruebas, Finalizado, Publicado)
- Vinculación con papers/artículos resultantes

### 3. Sistema de Tareas (Core del sistema)

**Tablero Maestro con todas las tareas, filtrable por:**

- Grupo asignado
- Proyecto asociado
- Estado
- Prioridad
- Persona asignada

**Cada tarea debe tener:**

- Título y descripción detallada
- Contexto necesario para ejecutarla
- Objetivos/criterios de aceptación
- Grupo(s) responsable(s) - puede ser más de uno
- Persona(s) asignada(s) dentro del grupo
- Etiquetas múltiples: tipo de tarea, tecnología, área
- Estado: Backlog, Por Hacer, En Progreso, En Revisión, Completado, Bloqueado
- Prioridad: Crítica, Alta, Media, Baja
- Fechas: creación, inicio, deadline, completado
- Dependencias: qué tareas bloquea y por cuáles está bloqueada
- Adjuntos: links a documentos, código, referencias
- Comentarios/notas de los miembros
- Registro de cambios de estado (historial)

### 4. Gestión de Dependencias entre Tareas

- Una tarea puede depender de una o varias tareas
- Sistema de bloqueo: si Tarea A depende de Tarea B, A no puede iniciarse hasta que B esté completa
- Visualización de dependencias en formato gráfico (opcional pero deseable)

### 5. Documentación y Referencias

- Repositorio de documentos por proyecto
- Categorización: Metodología, Estado del Arte, Resultados, Tutoriales
- Versionado de documentos
- Referencias bibliográficas (papers, artículos)
- Links a repositorios de GitHub/GitLab

### 6. Gestión de Reuniones

- Programación de reuniones (Daily, Weekly, Monthly) normalmente por grupo o generales
- Tipo: Stand-up, Sync, Review, Docencia
- Asistentes
- Notas/minutas de reunión
- Acuerdos y action items

### 7. Dashboard y Reportes

- Vista general del semillero: tareas activas, completadas, bloqueadas
- Vista por grupo: carga de trabajo, performance
- Vista por proyecto: progreso general, timeline
- Vista personal: mis tareas, mis deadlines
- Métricas: tiempo promedio de completado, tareas en riesgo

### 8. Gestión de Papers y Publicaciones

- Registro de papers en preparación
- Secciones del paper y responsables
- Estado de revisión
- Journals target
- Fechas de submisión
- Resultado (aceptado, rechazado, revisiones)

### 9. Consideraciones Adicionales

- ¿Cómo manejar tareas recurrentes? (ej: reuniones semanales)
- ¿Cómo versionar documentos?
- ¿Cómo manejar sub-tareas?
- ¿Recomendaciones para campos JSONB que den flexibilidad?