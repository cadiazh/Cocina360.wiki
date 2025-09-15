Estas reglas son obligatorias para todos los miembros del equipo durante el desarrollo del proyecto. Si un compañero envía un **push** que no siga estas normas, debe ser remitido a esta documentación para corregirlo.

---

## 1. Reglas para Rutas (urls.py)
- **1.1 Asociación a una Vista**:  
  Toda ruta debe estar asociada a una **vista** válida, que debe ser una clase que extienda de `View` o `ListView`, `DetailView`, etc., dependiendo del caso.
  
- **1.2 Convención de Nombres**:  
  Las rutas deben seguir un patrón **semántico y en minúsculas**. Ejemplo: `/recetas/lista/`, `/recetas/crear/`, `/usuario/login/`.

- **1.3 Rutas No Huérfanas**:  
  No se permiten rutas definidas sin una vista asociada. Cada ruta debe tener su **función** y **propósito** en la aplicación.

- **1.4 Archivo `urls.py` por App**:  
  Cada aplicación debe tener su propio archivo `urls.py`, que debe ser importado en el archivo `urls.py` principal del proyecto.

---

## 2. Reglas para Controladores (Views)
- **2.1 Clases como Vistas**:  
  Todas las **vistas** deben implementarse como **clases** y no como funciones. Esto garantiza la coherencia en el manejo de las vistas.

- **2.2 Estructura de Clases de Vista**:  
  Las clases de vistas deben seguir la convención de nombrado **`NombrePageView`** (por ejemplo, `RecetaPageView`, `UsuarioPageView`) y cada clase debe encargarse de la lógica para un solo **template**.

- **2.2 Validación de Datos**:  
  Las vistas deben validar adecuadamente los datos de entrada antes de procesarlos. Cualquier dato ingresado por el usuario debe ser verificado.

- **2.3 Manejo de Excepciones**:  
  Las vistas deben manejar las excepciones de forma clara, proporcionando mensajes informativos en caso de error.

- **2.4 Retorno de Templates Válidos**:  
  Cada vista debe retornar un template **HTML válido**. No deben existir vistas que devuelvan datos sin procesar, como objetos crudos.

---

## 3. Reglas para Modelos (models.py)
- **3.1 Modelos Definidos en el Diagrama de Clases**:  
  Solo deben existir modelos que sean **parte del diagrama de clases**. Esto asegura que las entidades reflejen adecuadamente los objetos y relaciones del dominio.

- **3.2 Relaciones entre Modelos**:  
  Usa correctamente las relaciones de **ForeignKey**, **OneToOneField** o **ManyToManyField** según sea necesario para reflejar las relaciones entre las entidades.

- **3.2 Nombres de Modelos**:  
  Los modelos deben estar nombrados utilizando **PascalCase** (por ejemplo, `Receta`, `Comentario`, `Categoria`).

---

## 4. Reglas para Templates (HTML)
- **4.1 Formato HTML Válido**:  
  Todos los **templates** deben estar en formato **HTML válido**.

- **4.2 Herencia de Plantillas**:  
  Todos los templates deben **extender de `base.html`**, la plantilla base que define la estructura común de la página (cabecera, pie de página, etc.).

- **4.3 Lógica en Templates**:  
  No debe haber **lógica compleja** en los templates. Solo se permiten **bucles simples** y **condicionales**. La lógica de negocio debe permanecer en las vistas y modelos.

- **4.4 Organización de Templates**:  
  Los templates deben estar organizados en carpetas según su modelo de proveniencia. Ejemplo: `templates/recetas/receta_list.html`, `templates/usuarios/login.html`.

---

## 5. Reglas Generales del Proyecto
- **.1 Guía de Estilo de Programación**:  
  Todo el código debe seguir la **Guía de Estilo de Programación** previamente definida.

- **5.2 Nombres Descriptivos**:  
  Los nombres de **funciones**, **clases** y **variables** deben ser **descriptivos** y consistentes. Evita abreviaturas innecesarias o confusas.

- **5.3 Código con Propósito Claro**:  
  Ningún código debe ser añadido sin un **propósito claro**. Cada línea de código debe tener una razón para existir y debe aportar al funcionamiento del proyecto.

- **5.4 Control de Versiones**:  
  Cada miembro del equipo debe hacer uso adecuado de las herramientas de control de versiones, realizando **commits** claros y frecuentes. Los **mensajes de commit** deben describir claramente el cambio realizado.

---

## 6. Ejemplo de Código

```python
# models.py
class Receta(models.Model):
    """
    Clase que representa una receta de cocina.
    """
    nombre = models.CharField(max_length=255)
    descripcion = models.TextField()
    ingredientes = models.ManyToManyField('Ingrediente')
    
# views.py
class RecetaPageView(View):
    """
    Vista para mostrar los detalles de una receta.
    """
    def get(self, request, pk):
        receta = Receta.objects.get(id=pk)
        return render(request, 'receta/receta_detail.html', {'receta': receta})

# urls.py
path('receta/<int:pk>/', RecetaPageView.as_view(), name='receta-detail'),
