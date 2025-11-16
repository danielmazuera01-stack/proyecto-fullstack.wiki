## Diagrama de Clases

Modelo principal del sistema:

Persona
- id: UUID
- nombre: String
- email: String
- proyectos: Proyecto[]

Proyecto
- id: UUID
- titulo: String
- descripcion: String
- personaId: UUID
- tareas: Tarea[]

Tarea
- id: UUID
- titulo: String
- descripcion: String
- estado: String
- fechaEntrega: Date
- proyectoId: UUID
