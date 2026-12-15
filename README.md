# Bookly

Bookly es una tienda web de libros desarrollada con Django. Permite descubrir y buscar libros, mantener un carrito de compras, gestionar direcciones y perfiles, pagar pedidos mediante Flow, seguir el estado de cada compra y administrar el catálogo desde paneles exclusivos para administradores.

El proyecto está preparado para ejecutarse localmente y desplegarse en Render, usando MySQL como base de datos principal, WhiteNoise para archivos estáticos, Brevo/Anymail para correos y ReportLab para generar boletas PDF.

## Funcionalidades

### Catálogo y descubrimiento

- Catálogo de libros activos con paginación.
- Filtro de libros por rango de precio.
- Ficha detallada con SKU, autor, editorial, categoría, etiquetas, descripción, formato, peso, dimensiones, año, páginas e idioma.
- Libros relacionados por categoría.
- Buscador por título, autor y categoría.
- Sección de ofertas con descuentos.
- Recomendaciones personalizadas para usuarios autenticados y recomendaciones de los libros más vendidos para visitantes.
- Entrenamiento de recomendaciones con TruncatedSVD y generación de métricas e informes.

### Cuenta y autenticación

- Registro e inicio de sesión con nombre de usuario o correo electrónico.
- Validación de contraseñas en el registro y cambio de contraseña.
- Recuperación de contraseña por correo electrónico.
- Perfil con nombre, apellido, correo, teléfono, RUT y tipo de documento.
- Administración de hasta dos direcciones de despacho.
- Dirección predeterminada y selección de dirección para el checkout.
- Solicitud de eliminación de cuenta con periodo de gracia de 30 días.
- Recuperación automática de una cuenta si el usuario inicia sesión durante el periodo de gracia.
- Eliminación permanente mediante comando de administración.

### Carrito y checkout

- Carrito administrado desde JavaScript en el navegador.
- Diferentes etapas de compra: carrito, datos y dirección, entrega y pago.
- Validación de datos personales y dirección antes de continuar.
- Selección de tipo de despacho y cálculo del costo de envío.
- Cupones `BOOKLY10` y `BOOKLY15` para descuentos del 10 % y 15 %.
- Control para impedir reutilizar un cupón en una cuenta.
- Creación de pedidos con detalle individual de libros, cantidades y precios al momento de compra.
- Cancelación automática de pagos pendientes después de 15 minutos.

### Pagos con Flow

- Creación de una transacción en Flow con firma HMAC.
- Redirección al checkout de Flow.
- Rutas de retorno y callback.
- Consulta del estado de pago.
- Registro de estados `creada`, `pagada`, `cancelada` o `error`.
- Actualización atómica del inventario una sola vez al confirmar el pago.
- Registro del cupón utilizado y marcado de ventas pagadas.
- Integración disponible tanto con el sandbox como con la URL configurada de la API de Flow.

### Pedidos y seguimiento

- Historial de pedidos paginable por usuario.
- Descarga de boleta electrónica en PDF.
- Confirmación de pedido.
- Estados de seguimiento: solicitud de compra, confirmación de productos, preparación, en camino y entregado.
- Fecha estimada de entrega.
- Cancelación de pedidos pendientes vencidos.
- Envíos transaccionales por correo al confirmar la compra y al cambiar el estado.

### Correo electrónico

- Correos HTML y texto plano.
- Boleta de compra adjunta en PDF.
- Confirmación inicial de pedido.
- Cambios de estado de seguimiento.
- Aviso al cambiar la contraseña.
- Restablecimiento de contraseña.
- Integración con Brevo mediante django-anymail.

### Administración

- Administración de Django en `/admin/`.
- Gestión personalizada de libros, pedidos, direcciones y perfiles.
- CRUD administrativo de libros.
- Activación, desactivación y desactivación masiva de libros.
- Edición de stock.
- Gestión de estado, seguimiento y fecha estimada de entrega de pedidos.
- Eliminación de pedidos.
- Buscador y paginación en los paneles personalizados.
- Permisos por superusuario, usuario staff o perfil con rol `admin`.

### Analíticas

- Panel exclusivo para administradores.
- Facturación total de pedidos pagados.
- Cantidad de pedidos pagados y unidades vendidas.
- Libros más vendidos.
- Ingresos agrupados por mes.
- Distribución de pedidos pagados, en camino y cancelados.
- Filtros por año y mes.
- Inventario crítico para libros con 5 unidades o menos.

### Recomendaciones y ciencia de datos

- Modelo colaborativo sintético basado en categorías y compras simuladas.
- Reducción de dimensionalidad con TruncatedSVD de scikit-learn.
- Generación de 15 recomendaciones por libro activo.
- Métricas de pérdida, varianza explicada y Precision@K.
- Matriz de confusión y informe de clasificación.
- Exportación de imágenes de métricas en `core/ml_reports/`.

## Tecnologías

### Backend

- Python
- Django 5.2
- Django Admin
- django-anymail
- django-extensions
- Gunicorn
- Whitenoise

### Base de datos

- MySQL mediante `mysqlclient`
- SQLite disponible como archivo local `db.sqlite3`, aunque la configuración actual apunta a MySQL

### Frontend

- HTML5 y templates de Django
- CSS
- JavaScript nativo
- Django Humanize
- SweetAlert utilizado en confirmaciones administrativas
- JSON y `sessionStorage` para el carrito

### Pagos y correo

- Flow Payment API
- Brevo a través de Anymail
- ReportLab para PDF
- HMAC/SHA256 para firmar parámetros enviados a Flow

### Ciencia de datos

- NumPy
- pandas
- scikit-learn
- Matplotlib
- Seaborn

## Estructura del proyecto

```text
bookly/
├── Bookly/                 # Configuración principal de Django
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── core/                   # Aplicación principal
│   ├── management/         # Comandos de mantenimiento y ML
│   ├── migrations/         # Migraciones de la base de datos
│   ├── static/core/        # CSS, JavaScript e imágenes
│   ├── templates/core/     # Plantillas HTML y correos
│   ├── admin.py
│   ├── auth_backends.py
│   ├── emails.py
│   ├── forms.py
│   ├── models.py
│   ├── receipts.py
│   ├── signals.py
│   ├── tests.py
│   └── views.py
├── db.sqlite3              # Base de datos SQLite local incluida
├── manage.py
├── requirements.txt
└── README.md
```

## Requisitos

- Python 3.10 o superior recomendado
- Base de datos MySQL para la configuración actual
- Cuenta de Flow para pagos reales o sandbox
- Cuenta de Brevo para enviar correos

## Instalación local

### 1. Crear el entorno virtual

```bash
cd bookly
python -m venv venv
venv\Scripts\activate
```

En PowerShell, si la ejecución de scripts está bloqueada:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 2. Instalar dependencias

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configurar variables de entorno

Crea un archivo `.env` en la raíz del proyecto con los valores necesarios:

```dotenv
DJANGO_SECRET_KEY=una-clave-secreta-larga
DJANGO_ENV=development

DB_NAME=nombre_base
DB_USER=usuario
DB_PASSWORD=contraseña
DB_HOST=host_mysql
DB_PORT=3306

FLOW_BASE_URL=https://sandbox.flow.cl/api
FLOW_API_KEY=tu-api-key
FLOW_SECRET=tu-secret

SITE_BASE_URL=http://localhost:8000

BREVO_API_KEY=tu-api-key-brevo
DEFAULT_FROM_EMAIL=correo@dominio.cl
```

No debes subir `.env`, claves de Flow ni claves de Brevo al repositorio.

### 4. Ejecutar migraciones

```bash
python manage.py migrate
```

### 5. Crear un usuario administrador

```bash
python manage.py createsuperuser
```

También puedes asignar el rol `admin` desde el perfil del usuario.

### 6. Iniciar el servidor

```bash
python manage.py runserver
```

Abre `http://127.0.0.1:8000/`.

> La configuración de [`settings.py`](./Bookly/settings.py) usa MySQL y espera las variables `DB_*`. Para desarrollo rápido con SQLite requeriría configurar temporalmente otro backend de base de datos.

## Variables de entorno

| Variable | Uso |
|---|---|
| `DJANGO_SECRET_KEY` | Firma de cookies, sesiones y tokens de Django |
| `DJANGO_ENV` | Usa `production` para activar ajustes seguros de producción |
| `DB_NAME` | Nombre de la base de datos MySQL |
| `DB_USER` | Usuario de MySQL |
| `DB_PASSWORD` | Contraseña de MySQL |
| `DB_HOST` | Host de MySQL |
| `DB_PORT` | Puerto de MySQL |
| `FLOW_BASE_URL` | API de Flow, sandbox o producción |
| `FLOW_API_KEY` | API key de Flow |
| `FLOW_SECRET` | Secreto para firmar las solicitudes de Flow |
| `SITE_BASE_URL` | URL pública usada en correos |
| `BREVO_API_KEY` | API key de Brevo |
| `DEFAULT_FROM_EMAIL` | Remitente usado por los correos |

## Comandos útiles

### Ejecutar pruebas

```bash
python manage.py test
```

### Crear o aplicar migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

### Entrenar el modelo de recomendaciones

```bash
python manage.py train_recommendations
```

Este comando:

- utiliza los libros activos;
- crea 1000 usuarios sintéticos y compras simuladas;
- calcula recomendaciones con TruncatedSVD;
- guarda los resultados en `BookRecommendation`;
- genera la matriz de confusión y los gráficos de métricas dentro de `core/ml_reports/`.

### Cancelar pedidos vencidos

```bash
python manage.py cleanup_expired_orders
```

Cancela pedidos creados hace más de 15 minutos que todavía no llegaron a confirmación.

### Eliminar cuentas vencidas

```bash
python manage.py cleanup_deleted_accounts
```

Elimina definitivamente las cuentas cuyo periodo de gracia de 30 días haya terminado.

### Generar pedidos ficticios

```bash
python manage.py seed_orders --count 50
```

La cantidad debe estar entre 50 y 100. Los pedidos se distribuyen entre los últimos 6 y 12 meses.

### Recolectar archivos estáticos

```bash
python manage.py collectstatic --noinput
```

### Generar un diagrama del modelo

```bash
python manage.py graph_models core -o core/models.png
```

## Rutas principales

| Ruta | Descripción |
|---|---|
| `/` | Catálogo principal y recomendaciones |
| `/search/?q=...` | Búsqueda de libros |
| `/libros/<sku>/` | Detalle de un libro |
| `/ofertas/` | Libros con descuento |
| `/register/` | Registro |
| `/login/` | Inicio de sesión |
| `/carrito/` | Carrito |
| `/checkout/` | Datos y direcciones |
| `/entrega/` | Selección de entrega |
| `/pago/` | Confirmación y pago |
| `/flow/return/` | Retorno desde Flow |
| `/flow/callback/` | Confirmación asíncrona de Flow |
| `/mis_pedidos/` | Historial de pedidos |
| `/mi-perfil/` | Perfil y direcciones |
| `/mi-contrasena/` | Cambio de contraseña |
| `/analiticas/` | Analíticas administrativas |
| `/admin/libros/` | Gestión personalizada de libros |
| `/admin/pedidos/` | Gestión personalizada de pedidos |
| `/admin/` | Administración nativa de Django |

## Modelos principales

- `Book`: catálogo, precios, descuentos, stock y información bibliográfica.
- `BookRecommendation`: recomendaciones generadas y ranking por libro.
- `Order`: datos del pedido, pago, envío, seguimiento y estado.
- `OrderItem`: productos incluidos en una orden y precio histórico.
- `Address`: direcciones de despacho de los usuarios.
- `CouponRedemption`: registro de cupones utilizados por usuario.
- `Profile`: rol, RUT, teléfono, tipo de documento y estado de eliminación.

## Flujo de compra

1. El usuario navega el catálogo y agrega libros al carrito.
2. El usuario inicia sesión y completa sus datos personales.
3. Selecciona o crea una dirección de despacho.
4. El sistema obtiene la dirección seleccionada, el costo de envío y los cupones disponibles.
5. Se crea un pedido con estado `created`.
6. Django firma y envía la solicitud de pago a Flow.
7. El usuario completa el pago en Flow.
8. Flow consulta el retorno o ejecuta el callback.
9. El pedido pasa a `paid`, se descuenta el stock y se registra el cupón.
10. Se envían la boleta PDF y el correo de estado inicial.
11. El administrador actualiza el seguimiento y el usuario puede revisar el pedido.

## Seguridad y producción

Cuando `DJANGO_ENV=production`, Django activa:

- `DEBUG=False`
- redirección HTTPS;
- cookies de sesión y CSRF seguras;
- HSTS;
- SSL obligatorio para la conexión configurada a MySQL;
- ajuste de redirección SSL.

En Render deben configurarse las variables de entorno listadas anteriormente y el comando de inicio puede ser:

```bash
gunicorn Bookly.wsgi:application
```

Antes de desplegar:

```bash
python manage.py migrate
python manage.py collectstatic --noinput
```

## Despliegue con Render

Configuración base:

- Runtime: Python
- Build: `pip install -r requirements.txt`
- Start: `gunicorn Bookly.wsgi:application`
- Base de datos: MySQL externa o gestionada
- Static: recolectado con `collectstatic` y servido por WhiteNoise

El host `bookly-6dsb.onrender.com` ya está incluido en `ALLOWED_HOSTS`. Si se usa otro dominio, debe agregarse en [`settings.py`](./Bookly/settings.py).
