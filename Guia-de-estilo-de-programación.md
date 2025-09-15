## 1. Convenciones de Nombres

### Clases:
- Usar **UpperCamelCase** para las clases.
  - Ejemplo: `Usuario`, `Receta`, `Comentario`, `PerfilUsuario`.

### Funciones y Métodos:
- Usar **lower_snake_case** para funciones y métodos.
  - Ejemplo: `crear_receta()`, `guardar_comentario()`, `calificar_receta()`.

### Variables y Atributos:
- Usar **lower_snake_case** para variables y atributos.
  - Ejemplo: `nombre_receta`, `fecha_creacion`, `ingredientes_receta`.

- **Relaciones entre modelos**:
  - Las relaciones entre modelos no siguen un formato específico, pero deben ser **nemotécnicas**.
  - Ejemplo: `usuario`, `receta`, `comentarios_receta`.

### Rutas:
- Los nombres de las rutas deben estar en **snake_case** si son nombres compuestos.
  - Ejemplo: `/ver_receta/`, `/crear_receta/`.

## 2. Estilo de Código

### Líneas:
- Mantén las líneas de código con un máximo de **79 caracteres**. Esto mejora la legibilidad y facilita las revisiones de código.

### Bloques de Código:
- Deja una línea en blanco entre funciones y clases para mejorar la claridad del código.

### Comentarios:
- Usa **comentarios en español** y asegúrate de que sean claros y útiles.
- Utiliza **docstrings** (""" ... """) para documentar funciones y clases.
  - Ejemplo:
    ```python
    def crear_receta(titulo, descripcion):
        """
        Crea una nueva receta y la guarda en la base de datos.
        
        Parámetros:
        titulo (str): Título de la receta.
        descripcion (str): Descripción de la receta.
        
        Devuelve:
        Receta: La receta creada.
        """
    ```

## 3. Organización de Archivos

- **models/**: Archivos que contienen los modelos (e.g., `usuario.py`, `receta.py`).
- **views/**: Archivos con la lógica de las vistas (e.g., `views_recetas.py`, `views_comentarios.py`).
- **templates/**: Archivos HTML organizados por las aplicaciones (e.g., `receta_detail.html`, `comentarios.html`).
- **static/**: Archivos estáticos (CSS, JS, imágenes) organizados por tipo (e.g., `static/css/`, `static/js/`).

## 4. Buenas Prácticas

### Código Modular y Reutilizable:
- No repitas la lógica en varias funciones. Si una lógica es común, crea una función o método para reutilizarla.
  
### Validación de Datos:
- Valida siempre las entradas del usuario antes de procesarlas (e.g., validar formularios, entradas de texto).
  
### Manejo de Excepciones:
- Usa un manejo adecuado de excepciones con **mensajes claros** para el usuario y para los desarrolladores.
  - Ejemplo:
    ```python
    try:
        receta = Receta.objects.get(id=id_receta)
    except Receta.DoesNotExist:
        raise Http404("Receta no encontrada")
    ```

## 5. Revisión de Código (Code Review)

### Estándar del Equipo:
- Todos los miembros deben seguir estas reglas y aplicarlas durante el desarrollo.
  
### Uso de la Guía:
- Antes de hacer un merge al repositorio, revisa el código para asegurar que cumple con la guía de estilo.
  
### Proceso de Revisión:
- Los revisores deben usar esta guía como un **checklist** al aprobar o rechazar u
