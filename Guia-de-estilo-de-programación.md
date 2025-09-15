## 1. Convenciones de Nombres

### 1.1 Clases:
- Usar **UpperCamelCase** para las clases.
  - Ejemplo: `Usuario`, `Receta`, `Comentario`, `PerfilUsuario`.

### 1.2 Funciones y Métodos:
- Usar **lower_snake_case** para funciones y métodos.
  - Ejemplo: `crear_receta()`, `guardar_comentario()`, `calificar_receta()`.

### 1.3 Variables y Atributos:
- Usar **lower_snake_case** para variables y atributos.
  - Ejemplo: `nombre_receta`, `fecha_creacion`, `ingredientes_receta`.

- **Relaciones entre modelos**:
  - Las relaciones entre modelos no siguen un formato específico, pero deben ser **nemotécnicas**.
  - Ejemplo: `usuario`, `receta`, `comentarios_receta`.

### 1.4 Rutas:
- Los nombres de las rutas deben estar en **snake_case** si son nombres compuestos.
  - Ejemplo: `/ver_receta/`, `/crear_receta/`.

## 2. Estilo de Código

### 2.1cLíneas:
- Mantén las líneas de código con un máximo de **79 caracteres**. Esto mejora la legibilidad y facilita las revisiones de código.

### 2.2 Bloques de Código:
- Deja una línea en blanco entre funciones y clases para mejorar la claridad del código.

### 2.3 Comentarios:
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

* **3.1 models/**: Archivos que contienen los modelos (e.g., `usuario.py`, `receta.py`).
* **3.2 views/**: Archivos con la lógica de las vistas (e.g., `views_recetas.py`, `views_comentarios.py`).
* **3.3 templates/**: Archivos HTML organizados por las aplicaciones (e.g., `receta_detail.html`, `comentarios.html`).
* **3.4 static/**: Archivos estáticos (CSS, JS, imágenes) organizados por tipo (e.g., `static/css/`, `static/js/`).

## 4. Buenas Prácticas

### 4.1 Código Modular y Reutilizable:
- No repitas la lógica en varias funciones. Si una lógica es común, crea una función o método para reutilizarla.
  
### 4.2 Validación de Datos:
- Valida siempre las entradas del usuario antes de procesarlas (e.g., validar formularios, entradas de texto).
  
### 4.3 Manejo de Excepciones:
- Usa un manejo adecuado de excepciones con **mensajes claros** para el usuario y para los desarrolladores.
  - Ejemplo:
    ```python
    try:
        receta = Receta.objects.get(id=id_receta)
    except Receta.DoesNotExist:
        raise Http404("Receta no encontrada")
    ```

## 5. Revisión de Código (Code Review)

### 5.1 Estándar del Equipo:
- Todos los miembros deben seguir estas reglas y aplicarlas durante el desarrollo.
  
### 5.2Uso de la Guía:
- Antes de hacer un merge al repositorio, revisa el código para asegurar que cumple con la guía de estilo.
  
### 5.3 Proceso de Revisión:
- Los revisores deben usar esta guía como un **checklist** al aprobar o rechazar u
