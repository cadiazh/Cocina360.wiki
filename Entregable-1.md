# Cocina 360  
## 1. Logo
<p align="center">
  <img width="400" height="350" alt="logo1" src="https://github.com/user-attachments/assets/f5792153-8660-42a8-a41a-aa3985c72fd9" />
</p>

## 2. Modelo Verbal Definitivo 

Cocina 360 es una plataforma web interactiva diseñada para conectar a los entusiastas de la cocina. Permite a los usuarios descubrir, compartir y organizar recetas, ofreciendo una experiencia dinámica y participativa. Además, los usuarios pueden interactuar con el contenido a través de comentarios, valoraciones y la creación de colecciones personalizadas. Esto les permite guardar sus recetas favoritas y organizarlas de acuerdo a sus preferencias personales, creando una experiencia única y adaptada a sus necesidades culinarias.

### **2.1 Alcance del Proyecto:**

* Este proyecto abarca el diseño y desarrollo de una plataforma web con las siguientes funcionalidades:

* Descubrimiento de recetas: Los usuarios pueden explorar una amplia variedad de recetas clasificadas por tipo de comida, ingredientes, tiempo de preparación, dificultad, entre otros. Esto les permitirá descubrir nuevas opciones culinarias de manera fácil y rápida.

* Creación y gestión de recetas: Los usuarios tienen la capacidad de agregar sus propias recetas a la plataforma. Podrán incluir los ingredientes, pasos de preparación, fotos y otros detalles relevantes, lo que permitirá una rica variedad de contenidos culinarios generados por la comunidad.

* Interacción con el contenido: Los usuarios pueden comentar y valorar las recetas, fomentando un entorno colaborativo donde todos pueden compartir consejos, opiniones y mejoras para cada receta. Esta interacción también fortalecerá la comunidad de la plataforma.

* Sistema de registro y autenticación: Los usuarios deberán registrarse e iniciar sesión para crear y guardar sus recetas, así como para interactuar con las recetas existentes (comentarios, valoraciones). Este sistema garantizará que los usuarios puedan personalizar su experiencia y acceder a sus recetas y colecciones de manera segura.

### **2.2 Actores Involucrados:**
- **Usuarios finales:**  
  - Registrarse en la plataforma.  
  - Crear, editar, eliminar y buscar sus propias recetas.  
  - Consultar recetas de otros usuarios.  
  - Generar listas de ingredientes en PDF para facilitar la compra.  
- **Administradores:**  
  - Gestionar usuarios, recetas y el contenido general de la plataforma.  
  - Supervisar estadísticas y actividad de los usuarios.  
  - Mantener la integridad del sistema a través del panel de administración de Django.  

***
### **2.3 Beneficio de la Propuesta:**

Cocina 360 ofrece una plataforma integral para los amantes de la cocina, proporcionando un espacio donde pueden interactuar, compartir y organizar recetas de manera fácil y accesible. Además, fomenta la creatividad culinaria y la interacción entre usuarios, creando una comunidad activa de cocina. La personalización de colecciones permite una experiencia más organizada, mientras que las valoraciones y comentarios enriquecen la calidad del contenido disponible.

***
### **2.4 Funcionalidades principales:**  
1. Sistema de autenticación: registro, login y logout
2. CRUD completo para recetas, ingredientes y pasos de preparación.  
3. Búsqueda de recetas por nombre o ingrediente.  
4. Visualización detallada de recetas con instrucciones paso a paso.    
5. Estadísticas del sistema, como las recetas más vistas o más comentadas.  
6. Panel de administración para gestión global de usuarios y contenido.  

### **2.5 Beneficios esperados:**  
* Permitir que los usuarios compartan y organicen sus recetas en un solo lugar.  
* Fomentar la creación de comunidades alrededor de la cocina.  
* Facilitar la experiencia culinaria con pasos claros, ingredientes organizados y herramientas como el exportado a PDF.  
* Proveer estadísticas útiles para destacar recetas populares y mejorar la interacción.  

## 3. Diagrama de clases
<img width="960" height="775" alt="Untitled Diagram-Page-2 (1)" src="https://github.com/user-attachments/assets/5bba6579-65a2-4662-bb0d-f6975676a484" />


## 4. Diagrama de Arquitectura

![alt](url)

## Implementación en Django

### Models

```python
from django.db import models
from django.contrib.auth.models import User

class Recipe(models.Model):
    name = models.CharField(max_length=255)
    preparation_time = models.FloatField(null=True, blank=True)
    min_portion = models.IntegerField(null=True, blank=True)
    max_portion = models.IntegerField(null=True, blank=True)
    creator = models.ForeignKey(User, on_delete=models.CASCADE, related_name='recipes')

    def __str__(self):
        return self.name

class Ingredient(models.Model):
    recipe = models.ForeignKey(Recipe, related_name='ingredients', on_delete=models.CASCADE)
    name = models.CharField(max_length=255)

    def __str__(self):
        return self.name

class Step(models.Model):
    recipe = models.ForeignKey(Recipe, related_name='steps', on_delete=models.CASCADE)
    description = models.TextField()
    order = models.IntegerField()

    class Meta:
        ordering = ['order']

    def __str__(self):
        return f"Step {self.order} for {self.recipe.name}"

class UserIngredientCompletion(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    ingredient = models.ForeignKey(Ingredient, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)

    class Meta:
        unique_together = ('user', 'ingredient')

class UserStepCompletion(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    step = models.ForeignKey(Step, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)

    class Meta:
        unique_together = ('user', 'step')
```

### Forms

```python
from django import forms
from django.contrib.auth.models import User
from django.core.exceptions import ValidationError
from django.forms import ModelForm, inlineformset_factory
from .models import Recipe, Ingredient, Step

class RegisterForm(forms.Form):
    username = forms.CharField(
        max_length=150,
        required=True,
        widget=forms.TextInput(attrs={'placeholder': 'Username'})
    )
    password1 = forms.CharField(
        label="Password",
        required=True,
        widget=forms.PasswordInput(attrs={'placeholder': 'Password'})
    )
    password2 = forms.CharField(
        label="Confirm Password",
        required=True,
        widget=forms.PasswordInput(attrs={'placeholder': 'Confirm Password'})
    )
    def clean_username(self):
        username = self.cleaned_data['username']
        if User.objects.filter(username=username).exists():
            raise ValidationError("This username is already taken.")
        return username
    def clean(self):
        cleaned_data = super().clean()
        p1 = cleaned_data.get("password1")
        p2 = cleaned_data.get("password2")


class RecipeForm(ModelForm):
    class Meta:
        model = Recipe
        fields = ['name', 'preparation_time', 'min_portion', 'max_portion']
IngredientFormSet = inlineformset_factory(Recipe, Ingredient, fields=('name',), extra=3, can_delete=True)
StepFormSet = inlineformset_factory(Recipe, Step, fields=('order', 'description'), extra=3, can_delete=True)
```

### Views

```python
from django.shortcuts import render, get_object_or_404, redirect
from .models import Recipe, Ingredient, Step, UserIngredientCompletion, UserStepCompletion
from django.contrib.auth.models import User 
from django.contrib.auth import login
from .forms import RegisterForm, RecipeForm, IngredientFormSet, StepFormSet
from django.contrib.auth.decorators import login_required
from django.forms import modelformset_factory
from django.http import HttpResponseForbidden

def recipe_list(request):
    recipes = Recipe.objects.all()
    return render(request, 'recipes/recipe_list.html', {'recipes': recipes})


def recipe_detail(request, pk):
    recipe = get_object_or_404(Recipe, pk=pk)


    if request.user.is_authenticated:
        current_user = request.user
    else:

        try:
            current_user = User.objects.first()
            if not current_user:

                current_user = User.objects.create_user(username='guest_tester', password='password123')
                print("Created a temporary guest_tester user for anonymous access.")
        except Exception as e:

            print(f"Could not get or create a user for anonymous access: {e}")
 
            return render(request, 'recipes/error.html', {'message': 'User context missing for anonymous access.'})



    ingredients_with_status = []
    for ingredient in recipe.ingredients.all():
        completion, created = UserIngredientCompletion.objects.get_or_create(
            user=current_user, ingredient=ingredient 
        )
        ingredients_with_status.append({
            'ingredient': ingredient,
            'completed': completion.completed
        })

    steps_with_status = []
    for step in recipe.steps.all():
        completion, created = UserStepCompletion.objects.get_or_create(
            user=current_user, step=step 
        )
        steps_with_status.append({
            'step': step,
            'completed': completion.completed
        })

    return render(request, 'recipes/recipe_detail.html', {
        'recipe': recipe,
        'ingredients_with_status': ingredients_with_status,
        'steps_with_status': steps_with_status,
        'user_is_authenticated': request.user.is_authenticated 
    })


def toggle_ingredient_completion(request, recipe_pk, ingredient_pk):
    if request.method == 'POST':

        if request.user.is_authenticated:
            current_user = request.user
        else:
            current_user = User.objects.first()
            if not current_user:
 
                return redirect('recipe_list') 


        ingredient = get_object_or_404(Ingredient, pk=ingredient_pk)
        completion, created = UserIngredientCompletion.objects.get_or_create(
            user=current_user, ingredient=ingredient 
        )
        completion.completed = not completion.completed
        completion.save()
    return redirect('recipe_detail', pk=recipe_pk)


def toggle_step_completion(request, recipe_pk, step_pk):
    if request.method == 'POST':
 
        if request.user.is_authenticated:
            current_user = request.user
        else:
            current_user = User.objects.first() 
            if not current_user:

                return redirect('recipe_list') 


        step = get_object_or_404(Step, pk=step_pk)
        completion, created = UserStepCompletion.objects.get_or_create(
            user=current_user, step=step
        )
        completion.completed = not completion.completed
        completion.save()
    return redirect('recipe_detail', pk=recipe_pk)

def register(request):
    if request.method == 'POST':
        form = RegisterForm(request.POST)
        if form.is_valid():
            user = User.objects.create_user(
                username=form.cleaned_data['username'],
                password=form.cleaned_data['password1']
            )
            login(request, user)
            return redirect('recipe_list')
    else:
        form = RegisterForm()
    return render(request, 'registration/register.html', {'form': form})



@login_required
def recipe_create(request):
    if request.method == 'POST':
        form = RecipeForm(request.POST)
        ingredient_formset = IngredientFormSet(request.POST)
        step_formset = StepFormSet(request.POST)
        if form.is_valid() and ingredient_formset.is_valid() and step_formset.is_valid():
            recipe = form.save(commit=False)
            recipe.creator = request.user
            recipe.save()
            ingredient_formset.instance = recipe
            ingredient_formset.save()
            step_formset.instance = recipe
            step_formset.save()
            return redirect('recipe_detail', pk=recipe.pk)
    else:
        form = RecipeForm()
        ingredient_formset = IngredientFormSet()
        step_formset = StepFormSet()
    return render(request, 'recipes/recipe_form.html', {
        'form': form,
        'ingredient_formset': ingredient_formset,
        'step_formset': step_formset,
    })

@login_required
def recipe_delete(request, pk):
    recipe = get_object_or_404(Recipe, pk=pk)
    if recipe.creator != request.user:
        return HttpResponseForbidden("You are not allowed to delete this recipe.")
    if request.method == 'POST':
        recipe.delete()
        return redirect('recipe_list')
    return render(request, 'recipes/recipe_confirm_delete.html', {'recipe': recipe})
```

### Urls

```python
from django.urls import path, include
from . import views

urlpatterns = [
    path('', views.recipe_list, name='recipe_list'),
    path('<int:pk>/', views.recipe_detail, name='recipe_detail'),
    path('<int:recipe_pk>/ingredient/<int:ingredient_pk>/toggle/', views.toggle_ingredient_completion, name='toggle_ingredient_completion'),
    path('<int:recipe_pk>/step/<int:step_pk>/toggle/', views.toggle_step_completion, name='toggle_step_completion'),
    path('recipes/<int:pk>/delete/', views.recipe_delete, name='recipe_delete'),
    # Auth
    path('accounts/', include('django.contrib.auth.urls')),  # login, logout, password reset
    # Registration
    path('accounts/register/', views.register, name='register'),
    # Recipe creation
    path('recipes/new/', views.recipe_create, name='recipe_create'),
]
```