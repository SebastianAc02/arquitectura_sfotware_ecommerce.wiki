<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guía de Estilo de Programación — Kibo</h1>
<blockquote>
<p><strong>Guía base adoptada:</strong> <a href="https://peps.python.org/pep-0008/">PEP 8 – Style Guide for Python Code</a></p>
<p>PEP 8 es el estándar oficial de Python, mantenido por la Python Software Foundation. En Kibo lo adoptamos como base y añadimos reglas específicas para Django y para las convenciones propias del equipo.</p>
</blockquote>
<hr>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#1-por-qu%C3%A9-pep-8">Por qué PEP 8</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#2-herramienta-de-verificaci%C3%B3n-autom%C3%A1tica">Herramienta de verificación automática</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#3-formato-general-del-c%C3%B3digo">Formato general del código</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#4-nomenclatura">Nomenclatura</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#5-imports">Imports</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#6-modelos-django">Modelos Django</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#7-vistas-views">Vistas (Views)</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#8-urls">URLs</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#9-templates">Templates</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#10-comentarios-y-docstrings">Comentarios y docstrings</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#11-comentario-de-autor-obligatorio">Comentario de autor obligatorio</a></li>
<li><a href="https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#12-qu%C3%A9-no-hacer--resumen-de-violaciones-frecuentes">Qué NO hacer — Resumen de violaciones frecuentes</a></li>
</ol>
<hr>
<h2>1. Por qué PEP 8</h2>
<p>PEP 8 fue elegida porque:</p>
<ul>
<li>Es el estándar de facto de toda la comunidad Python y Django.</li>
<li>Hace el código predecible: cualquier desarrollador Python puede leer el proyecto sin aprender reglas nuevas.</li>
<li>Tiene soporte de herramientas automáticas (<code>flake8</code>), lo que elimina discusiones subjetivas en code reviews.</li>
<li>Django mismo está escrito siguiendo PEP 8, por lo que la guía es coherente con el framework que usamos.</li>
</ul>
<p><strong>Principio central de PEP 8 que guía toda esta guía:</strong></p>
<blockquote>
<p><em>"El código se lee muchas más veces de las que se escribe."</em></p>
</blockquote>
<hr>
<h2>2. Herramienta de verificación automática</h2>
<p>Usamos <strong><code>flake8</code></strong> para verificar que el código cumple PEP 8 antes de cada push.</p>
<h3>Instalación</h3>
<pre><code class="language-bash">pip install flake8
</code></pre>
<h3>Uso</h3>
<pre><code class="language-bash"># Verificar un archivo
flake8 store/models.py

# Verificar todo el proyecto
flake8 .
</code></pre>
<h3>Configuración del proyecto</h3>
<p>Crear el archivo <code>.flake8</code> en la raíz del proyecto con este contenido:</p>
<pre><code class="language-ini">[flake8]
max-line-length = 119
exclude =
    migrations,
    .git,
    __pycache__,
    venv,
    staticfiles
</code></pre>
<blockquote>
<p><strong>Regla del equipo:</strong> No se aprueba ningún Pull Request que tenga errores de <code>flake8</code>. Correr <code>flake8 .</code> antes de abrir un PR es responsabilidad del autor.</p>
</blockquote>
<hr>
<h2>3. Formato general del código</h2>
<h3>Indentación</h3>
<p>PEP 8 exige <strong>4 espacios</strong> por nivel. Nunca usar tabs.</p>
<pre><code class="language-python"># ✅ Correcto
def get_total(self):
    total = 0
    for item in self.items.all():
        total += item.get_subtotal()
    return total

# ❌ Incorrecto — 2 espacios
def get_total(self):
  total = 0
  return total
</code></pre>
<h3>Longitud de línea</h3>
<p>Máximo <strong>119 caracteres</strong> por línea (PEP 8 recomienda 79, pero en proyectos Django modernos 119 es ampliamente aceptado).</p>
<p>Cuando una línea es demasiado larga, se rompe usando paréntesis:</p>
<pre><code class="language-python"># ✅ Correcto
from store.models import (
    Product,
    Category,
    Cart,
    Order,
)

# ✅ Correcto — query larga
products = Product.objects.filter(
    category=category,
    is_active=True,
    stock__gt=0,
).order_by('-created_at')

# ❌ Incorrecto
from store.models import Product, Category, Cart, Order, CartItem, OrderItem, Review, Wishlist
</code></pre>
<h3>Líneas en blanco</h3>
<ul>
<li><strong>2 líneas en blanco</strong> entre funciones y clases a nivel de módulo.</li>
<li><strong>1 línea en blanco</strong> entre métodos dentro de una clase.</li>
</ul>
<pre><code class="language-python"># ✅ Correcto
class Product(models.Model):
    name = models.CharField(max_length=200)

    def is_available(self):
        return self.is_active and self.stock &gt; 0

    def reduce_stock(self, qty):
        self.stock -= qty
        self.save()


class Category(models.Model):
    name = models.CharField(max_length=100)
</code></pre>
<h3>Espacios alrededor de operadores</h3>
<pre><code class="language-python"># ✅ Correcto
subtotal = price * quantity
is_valid = stock &gt; 0

# ❌ Incorrecto
subtotal=price*quantity
is_valid=stock&gt;0
</code></pre>
<hr>
<h2>4. Nomenclatura</h2>
<p>Esta es la sección más importante para mantener consistencia en todo el proyecto.</p>

Elemento | Convención | Ejemplo
-- | -- | --
Variables y funciones | snake_case | get_total, user_profile
Clases y Modelos | PascalCase | UserProfile, OrderItem
Constantes | UPPER_SNAKE_CASE | MAX_ITEMS, STATUS_PENDING
Apps Django | snake_case corto | store, accounts, admin_panel
Templates | snake_case.html | product_detail.html
URLs (names) | snake_case con prefijo de app | store:product_detail
Archivos estáticos | snake_case | main_styles.css


<hr>
<p><em>Última actualización: Marzo 2026 — Equipo Kibo</em></p></body></html><!--EndFragment-->
</body>
</html># Guía de Estilo de Programación — Kibo

> **Guía base adoptada:** [[PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)
>
> PEP 8 es el estándar oficial de Python, mantenido por la Python Software Foundation. En Kibo lo adoptamos como base y añadimos reglas específicas para Django y para las convenciones propias del equipo.

---

## Índice

1. [[Por qué PEP 8](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#1-por-qu%C3%A9-pep-8)](#1-por-qué-pep-8)
2. [[Herramienta de verificación automática](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#2-herramienta-de-verificaci%C3%B3n-autom%C3%A1tica)](#2-herramienta-de-verificación-automática)
3. [[Formato general del código](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#3-formato-general-del-c%C3%B3digo)](#3-formato-general-del-código)
4. [[Nomenclatura](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#4-nomenclatura)](#4-nomenclatura)
5. [[Imports](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#5-imports)](#5-imports)
6. [[Modelos Django](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#6-modelos-django)](#6-modelos-django)
7. [[Vistas (Views)](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#7-vistas-views)](#7-vistas-views)
8. [[URLs](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#8-urls)](#8-urls)
9. [[Templates](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#9-templates)](#9-templates)
10. [[Comentarios y docstrings](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#10-comentarios-y-docstrings)](#10-comentarios-y-docstrings)
11. [[Comentario de autor obligatorio](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#11-comentario-de-autor-obligatorio)](#11-comentario-de-autor-obligatorio)
12. [[Qué NO hacer — Resumen de violaciones frecuentes](https://claude.ai/chat/ad5f90bf-bc6f-465a-9866-b3396652873f#12-qu%C3%A9-no-hacer--resumen-de-violaciones-frecuentes)](#12-qué-no-hacer--resumen-de-violaciones-frecuentes)

---

## 1. Por qué PEP 8

PEP 8 fue elegida porque:

- Es el estándar de facto de toda la comunidad Python y Django.
- Hace el código predecible: cualquier desarrollador Python puede leer el proyecto sin aprender reglas nuevas.
- Tiene soporte de herramientas automáticas (`flake8`), lo que elimina discusiones subjetivas en code reviews.
- Django mismo está escrito siguiendo PEP 8, por lo que la guía es coherente con el framework que usamos.

**Principio central de PEP 8 que guía toda esta guía:**

> *"El código se lee muchas más veces de las que se escribe."*

---

## 2. Herramienta de verificación automática

Usamos **`flake8`** para verificar que el código cumple PEP 8 antes de cada push.

### Instalación

```bash
pip install flake8
```

### Uso

```bash
# Verificar un archivo
flake8 store/models.py

# Verificar todo el proyecto
flake8 .
```

### Configuración del proyecto

Crear el archivo `.flake8` en la raíz del proyecto con este contenido:

```ini
[flake8]
max-line-length = 119
exclude =
    migrations,
    .git,
    __pycache__,
    venv,
    staticfiles
```

> **Regla del equipo:** No se aprueba ningún Pull Request que tenga errores de `flake8`. Correr `flake8 .` antes de abrir un PR es responsabilidad del autor.

---

## 3. Formato general del código

### Indentación

PEP 8 exige **4 espacios** por nivel. Nunca usar tabs.

```python
# ✅ Correcto
def get_total(self):
    total = 0
    for item in self.items.all():
        total += item.get_subtotal()
    return total

# ❌ Incorrecto — 2 espacios
def get_total(self):
  total = 0
  return total
```

### Longitud de línea

Máximo **119 caracteres** por línea (PEP 8 recomienda 79, pero en proyectos Django modernos 119 es ampliamente aceptado).

Cuando una línea es demasiado larga, se rompe usando paréntesis:

```python
# ✅ Correcto
from store.models import (
    Product,
    Category,
    Cart,
    Order,
)

# ✅ Correcto — query larga
products = Product.objects.filter(
    category=category,
    is_active=True,
    stock__gt=0,
).order_by('-created_at')

# ❌ Incorrecto
from store.models import Product, Category, Cart, Order, CartItem, OrderItem, Review, Wishlist
```

### Líneas en blanco

- **2 líneas en blanco** entre funciones y clases a nivel de módulo.
- **1 línea en blanco** entre métodos dentro de una clase.

```python
# ✅ Correcto
class Product(models.Model):
    name = models.CharField(max_length=200)

    def is_available(self):
        return self.is_active and self.stock > 0

    def reduce_stock(self, qty):
        self.stock -= qty
        self.save()


class Category(models.Model):
    name = models.CharField(max_length=100)
```

### Espacios alrededor de operadores

```python
# ✅ Correcto
subtotal = price * quantity
is_valid = stock > 0

# ❌ Incorrecto
subtotal=price*quantity
is_valid=stock>0
```

---

## 4. Nomenclatura

Esta es la sección más importante para mantener consistencia en todo el proyecto.

| Elemento | Convención | Ejemplo |
|---|---|---|
| Variables y funciones | `snake_case` | `get_total`, `user_profile` |
| Clases y Modelos | `PascalCase` | `UserProfile`, `OrderItem` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_ITEMS`, `STATUS_PENDING` |
| Apps Django | `snake_case` corto | `store`, `accounts`, `admin_panel` |
| Templates | `snake_case.html` | `product_detail.html` |
| URLs (names) | `snake_case` con prefijo de app | `store:product_detail` |
| Archivos estáticos | `snake_case` | `main_styles.css` |

### Reglas adicionales de nomenclatura

**Los nombres deben ser descriptivos, no abreviados:**

```python
# ✅ Correcto
for order_item in order.items.all():
    subtotal = order_item.get_subtotal()

# ❌ Incorrecto — abreviaturas que no comunican nada
for oi in o.items.all():
    st = oi.gs()
```

**Los booleanos deben leerse como preguntas:**

```python
# ✅ Correcto
is_active = True
has_stock = False
is_admin = True

# ❌ Incorrecto
active = True
stock = False
admin = True
```

**Los métodos que retornan valores deben empezar con verbo:**

```python
# ✅ Correcto
def get_total(self): ...
def calculate_discount(self): ...
def is_available(self): ...

# ❌ Incorrecto
def total(self): ...
def discount(self): ...
def available(self): ...
```

---

## 5. Imports

PEP 8 define un orden estricto para los imports, separados por una línea en blanco:

```
1. Librería estándar de Python
2. Librerías de terceros (Django, Pillow, etc.)
3. Imports locales del proyecto
```

```python
# ✅ Correcto
# 1. Estándar
from decimal import Decimal

# 2. Terceros
from django.db import models
from django.contrib.auth.models import User
from django.db import transaction

# 3. Locales
from store.models import Cart, Order
from accounts.models import UserProfile
```

**Reglas adicionales:**

- Nunca usar `import *` (importa todo sin control).
- Un import por línea cuando se importan módulos completos.
- Agrupar imports del mismo módulo en una sola línea con paréntesis.

```python
# ✅ Correcto
from django.db import models, transaction
from django.contrib.auth.decorators import login_required

# ❌ Incorrecto
from django.db import *
import models, transaction
```

---

## 6. Modelos Django

### Orden interno de una clase Model

PEP 8 + convención Django establecen este orden dentro de un modelo:

```python
class Order(models.Model):
    # 1. Constantes y choices
    STATUS_CHOICES = [
        ('pending', 'Pendiente'),
        ('confirmed', 'Confirmado'),
        ('shipped', 'Enviado'),
        ('delivered', 'Entregado'),
        ('cancelled', 'Cancelado'),
    ]

    # 2. Campos
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    total = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='pending')
    created_at = models.DateTimeField(auto_now_add=True)

    # 3. Clase Meta
    class Meta:
        ordering = ['-created_at']

    # 4. __str__
    def __str__(self):
        return f"Orden #{self.id} — {self.user.username}"

    # 5. Métodos de negocio
    def calculate_total(self):
        return sum(item.get_subtotal() for item in self.items.all())

    def cancel(self):
        self.status = 'cancelled'
        self.save()
```

### Fat Model — la lógica va en el modelo

Siguiendo el principio **Fat Model, Thin View** del plan arquitectónico, toda lógica de negocio vive en el modelo:

```python
# ✅ Correcto — lógica en el modelo
class Product(models.Model):
    def is_available(self):
        return self.is_active and self.stock > 0

    def reduce_stock(self, qty):
        self.stock -= qty
        self.save()

# ❌ Incorrecto — lógica de negocio en la view
def checkout_view(request):
    product = Product.objects.get(id=product_id)
    if product.is_active and product.stock > 0:  # esto debe estar en el modelo
        product.stock -= quantity
        product.save()
```

---

## 7. Vistas (Views)

### Nombre de las vistas

Las vistas basadas en función usan `snake_case` terminando en `_view`. Las basadas en clase usan `PascalCase` terminando en `View`:

```python
# Function-based views
def product_list_view(request): ...
def checkout_view(request): ...

# Class-based views
class ProductListView(ListView): ...
class OrderCreateView(CreateView): ...
```

### Las views deben ser delgadas

Una view solo debe: recibir el request, llamar al modelo o servicio, y retornar una respuesta. Sin lógica de negocio.

```python
# ✅ Correcto — view delgada
def checkout_view(request):
    cart = request.user.cart
    order = OrderService.create_from_cart(cart)
    return redirect('store:order_detail', pk=order.pk)

# ❌ Incorrecto — view con lógica de negocio
def checkout_view(request):
    cart = request.user.cart
    total = sum(item.product.price * item.quantity for item in cart.items.all())
    order = Order.objects.create(user=request.user, total=total, status='pending')
    for item in cart.items.all():
        OrderItem.objects.create(order=order, product=item.product, ...)
        item.product.stock -= item.quantity
        item.product.save()
    cart.items.all().delete()
    return redirect(...)
```

---

## 8. URLs

### Formato de los `urlpatterns`

```python
# ✅ Correcto
app_name = 'store'

urlpatterns = [
    path('', views.home_view, name='home'),
    path('productos/', views.ProductListView.as_view(), name='product_list'),
    path('productos/<slug:slug>/', views.ProductDetailView.as_view(), name='product_detail'),
    path('carrito/', views.cart_view, name='cart'),
]
```

**Reglas:**

- Siempre definir `app_name` para usar namespaces (`store:product_detail`).
- Los `name` de las URLs usan `snake_case`.
- Las rutas de la URL terminan en `/`.
- Usar `<slug:slug>` para productos y categorías, no `<int:pk>` en URLs públicas.

---

## 9. Templates

### Nomenclatura de archivos

Los templates siguen la convención `app/accion_objeto.html`:

```
store/
  templates/
    store/
      product_list.html       ← lista de productos
      product_detail.html     ← detalle de un producto
      cart.html               ← carrito
      checkout.html           ← formulario de checkout
      order_confirm.html      ← confirmación de orden

accounts/
  templates/
    accounts/
      login.html
      register.html
      profile.html
```

### Lógica en templates

Los templates **solo muestran datos**, nunca los calculan:

```django
{# ✅ Correcto — el modelo calculó el total, el template solo lo muestra #}
<p>Total: ${{ cart.get_total }}</p>

{# ❌ Incorrecto — lógica de negocio en el template #}
{% set total = 0 %}
{% for item in cart.items.all %}
  {% set total = total + item.product.price * item.quantity %}
{% endfor %}
```

### Herencia de templates

Siempre extender del base correspondiente. Nunca mezclar las dos jerarquías:

```django
{# Tienda pública — siempre extiende de base_public #}
{% extends "base_public.html" %}

{# Panel admin — siempre extiende de base_admin #}
{% extends "base_admin.html" %}
```

---

## 10. Comentarios y docstrings

### Comentarios en línea

Deben explicar el **por qué**, no el qué. El código ya dice qué hace:

```python
# ✅ Correcto — explica la razón del diseño
# Copiamos el precio al momento de la compra para que facturas
# históricas no cambien si el precio del producto se actualiza.
unit_price = models.DecimalField(max_digits=10, decimal_places=2)

# ❌ Incorrecto — repite lo que el código ya dice
# campo de precio decimal con 10 dígitos y 2 decimales
unit_price = models.DecimalField(max_digits=10, decimal_places=2)
```

### Docstrings en métodos y clases

Usar docstrings en toda clase de modelo y en métodos que no sean obvios:

```python
class Cart(models.Model):
    """
    Carrito de compras — estado temporal del usuario.
    Se destruye al hacer checkout. Cada usuario tiene un solo carrito.
    """

    def get_total(self):
        """Retorna la suma de los subtotales de todos los items del carrito."""
        return sum(item.get_subtotal() for item in self.items.all())
```

---

## 11. Comentario de autor obligatorio

**Todo archivo `.py` del proyecto debe tener un comentario de autor en la primera línea.**

Este es un requisito del entregable (checklist #25) y sirve para tener trazabilidad de quién es responsable de cada módulo.

### Formato estándar

```python
# Author: Nombre Apellido
# Dominio: NOMBRE_DEL_DOMINIO — descripción breve de la responsabilidad del archivo
```

### Ejemplos por archivo

```python
# Author: Persona A
# Dominio: AUTH — Autenticación, roles y perfiles de usuario
```

```python
# Author: Persona B
# Dominio: CATÁLOGO — Modelos de productos, categorías y stock
```

```python
# Author: Persona A
# Dominio: INFRAESTRUCTURA — Configuración principal del proyecto Django
```

> **Regla:** Si dos personas trabajan en un archivo, se listan ambas: `# Author: Persona A, Persona B`

---

## 12. Qué NO hacer — Resumen de violaciones frecuentes

Esta tabla resume los errores más comunes que `flake8` detectará, más los que son convención del equipo:

| # | Violación | Ejemplo incorrecto | Solución |
|---|---|---|---|
| 1 | Usar tabs en vez de espacios | `→ def foo():` | 4 espacios siempre |
| 2 | Línea mayor a 119 caracteres | `from store.models import Product, Category, Cart, Order, CartItem, OrderItem, Review` | Romper con paréntesis |
| 3 | Sin líneas en blanco entre clases | `class A: ...class B: ...` | 2 líneas en blanco entre clases |
| 4 | `import *` | `from store.models import *` | Importar explícitamente |
| 5 | Imports desordenados | Locales antes que Django | Estándar → Terceros → Locales |
| 6 | Lógica de negocio en la view | Calcular totales en `checkout_view` | Moverlo al modelo o service |
| 7 | Lógica en templates | Cálculos con `{% for %}` en HTML | Solo mostrar datos del contexto |
| 8 | Nombres no descriptivos | `x`, `temp`, `data`, `obj` | Nombres que expliquen su propósito |
| 9 | Archivo sin comentario de autor | (archivo sin `# Author:`) | Agregar encabezado obligatorio |
| 10 | Mezclar jerarquías de templates | Admin extendiendo `base_public.html` | Cada sección tiene su propio base |

---

*Última actualización: Marzo 2026 — Equipo Kibo*