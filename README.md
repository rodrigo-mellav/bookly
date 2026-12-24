# Bookly

Bookly es un e-commerce de libros con catálogo, carrito y checkout, gestión de pedidos, analítica administrativa y recomendaciones basadas en ML.
Stack: Python 3.12+, Django 5.2.8, MySQL, JavaScript nativo, Flow Sandbox, Brevo/Anymail, ReportLab y scikit-learn.
Los pagos son exclusivamente de prueba: no se procesan pagos reales ni dinero en producción.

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

- Carrito administrado con JavaScript nativo y `localStorage`.
- Diferentes etapas de compra: carrito, datos y dirección, entrega y pago.
- Validación de datos personales y dirección antes de continuar.
- Selección de tipo de despacho y cálculo del costo de envío.
- Cupones `BOOKLY10` y `BOOKLY15` para descuentos del 10 % y 15 %.
- Control para impedir reutilizar un cupón en una cuenta.
- Creación de pedidos con detalle individual de libros, cantidades y precios al momento de compra.
- Cancelación automática de pagos pendientes después de 15 minutos.

### Pagos con Flow

- La configuración de referencia usa únicamente Flow Sandbox; no se ofrecen cobros productivos ni se procesa dinero real.
- Solicitudes firmadas con HMAC y rutas de retorno y callback para consultar el resultado de la prueba.
- Estados de pedido (`Order.status`): `created` (Creada), `paid` (Pagada), `canceled` (Cancelado) y `error` (Error).
- El inventario se actualiza una vez cuando la respuesta de prueba confirma el estado `paid`.
- `FLOW_MOCK=true` en desarrollo crea un pedido simulado sin llamar a Flow; no simula una confirmación de pago.
- `FLOW_BASE_URL` se puede configurar: mantenerlo en Sandbox y no usar URL ni credenciales productivas.

### Pedidos y seguimiento

- Historial de pedidos paginable por usuario.
- Descarga de comprobante PDF del pedido.
- Confirmación de pedido.
- Estados de seguimiento (`tracking_status`): `solicitud_compra` (Solicitud de compra), `confirmacion_productos` (Confirmación de productos), `preparando` (Preparando pedido), `en_camino` (En camino) y `entregado` (Entregado).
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
- Las métricas de TruncatedSVD se calculan con datos sintéticos de 1.000 usuarios simulados y sirven como demostración, no como evaluación de compras reales.

## Tecnologías

### Backend

- Python 3.12 o superior (requerido por las versiones fijadas de NumPy y SciPy).
- Django 5.2.8.
- `mysqlclient` 2.2.8 para MySQL.
- `django-anymail` 15.2 y `django-extensions` 4.1.
- `requests` 2.34.2 para las llamadas a Flow Sandbox.
- `gunicorn` 27.0.1 y `whitenoise` 6.12.0 para despliegue y archivos estáticos.
- `graphviz` 0.20.3 y `pydotplus` 2.0.2 para generar diagramas de modelos.

### Base de datos

- MySQL mediante `mysqlclient`; la configuración solicita conexión SSL.
- Si existe un `db.sqlite3` local, no es la base de datos activa: `Bookly/settings.py` configura MySQL. Usar SQLite requiere cambiar el backend.

### Frontend

- HTML5 y templates de Django
- CSS
- JavaScript nativo
- `localStorage` para conservar el carrito en el navegador; el proyecto no usa `sessionStorage` para este flujo.
- `django.contrib.humanize` (incluido con Django)
- SweetAlert utilizado en confirmaciones administrativas

### Pagos y correo

- Flow Payment API en Sandbox; no se procesan pagos reales ni dinero en producción.
- Brevo a través de `django-anymail` 15.2.
- ReportLab 4.4.4 para comprobantes PDF.
- HMAC/SHA256 de la biblioteca estándar para firmar solicitudes de prueba.

### Ciencia de datos

- NumPy 2.5.4, pandas 3.1.0, SciPy 1.18.1 y scikit-learn 1.9.1.
- Matplotlib 3.11.2 y Seaborn 0.13.2 para informes de métricas.

Las versiones indicadas corresponden a los pins de `requirements.txt`; el archivo contiene también dependencias transitivas y herramientas auxiliares.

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
├── manage.py
├── requirements.txt
└── README.md
```

## Requisitos

- Python 3.12 o superior.
- MySQL accesible por la aplicación; la configuración requiere SSL. Si MySQL escucha en el puerto local `3307`, configura `DB_PORT=3307`.
- `mysqlclient` puede requerir bibliotecas de desarrollo de MySQL y un compilador C, según el sistema operativo.
- Credenciales de Flow Sandbox para probar la integración; no se realizan cobros reales ni se procesa dinero en producción.
- Credenciales de Brevo para el envío real de correos; sin ellas, la integración de correo no queda configurada.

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
DJANGO_ENV=development
DJANGO_SECRET_KEY=una-clave-secreta-larga

DB_NAME=nombre_base
DB_USER=usuario
DB_PASSWORD=contraseña
DB_HOST=host_mysql
DB_PORT=3306

FLOW_BASE_URL=https://sandbox.flow.cl/api
FLOW_API_KEY=tu-api-key
FLOW_SECRET=tu-secret
FLOW_MOCK=false

SITE_BASE_URL=http://localhost:8000

BREVO_API_KEY=tu-api-key-brevo
DEFAULT_FROM_EMAIL=correo@dominio.cl
```

Este ejemplo configura Flow Sandbox, no pagos productivos. Para desarrollo aislado, `FLOW_MOCK=true` omite la llamada a Flow y solo crea un pedido simulado; debe usarse con `DJANGO_ENV=development`.

No subas `.env`, claves de Flow ni claves de Brevo al repositorio. La configuración de MySQL usa el puerto `3306` en este ejemplo; cámbialo si tu servidor local usa `3307`.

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

> La configuración de [`settings.py`](./Bookly/settings.py) usa MySQL y espera las variables `DB_*`. Un `db.sqlite3` local no cambia esa configuración; usar SQLite requiere cambiar temporalmente el backend.

## Variables de entorno

| Variable | Uso |
|---|---|
| `DJANGO_ENV` | `production` desactiva `DEBUG` y activa ajustes de seguridad; el ejemplo usa `development` |
| `DJANGO_SECRET_KEY` | Clave requerida para sesiones, cookies y tokens de Django |
| `DB_NAME` | Nombre de la base de datos MySQL |
| `DB_USER` | Usuario de MySQL |
| `DB_PASSWORD` | Contraseña de MySQL |
| `DB_HOST` | Host de MySQL |
| `DB_PORT` | Puerto de MySQL (no tiene valor predeterminado en `settings.py`) |
| `FLOW_BASE_URL` | Base de la API; el valor predeterminado es `https://sandbox.flow.cl/api`. Mantener en Sandbox |
| `FLOW_API_KEY` | Credencial de Flow Sandbox |
| `FLOW_SECRET` | Secreto Sandbox para firmar solicitudes |
| `FLOW_MOCK` | Predeterminado `false`; `true` solo con `DJANGO_ENV=development`, simula la creación del pedido sin llamar a Flow |
| `SITE_BASE_URL` | URL base usada para enlaces de correo; predeterminado `http://localhost:8000` |
| `BREVO_API_KEY` | API key de Brevo |
| `DEFAULT_FROM_EMAIL` | Remitente usado por los correos (sin valor predeterminado) |

`DEBUG` no se lee directamente del entorno: es `False` cuando `DJANGO_ENV=production` y `True` en los demás casos.

La integración documentada es exclusivamente de prueba con Flow Sandbox: no se procesan pagos reales ni dinero en producción. Aunque `FLOW_BASE_URL` es configurable, no lo apuntes a una URL productiva ni uses credenciales productivas.

## Comandos útiles

### Ejecutar pruebas

```bash
python manage.py test
```

Las pruebas de `core/tests.py` cubren administración de libros y pedidos, autenticación y checkout, eliminación de cuentas, creación y confirmación de pedidos Flow, recomendaciones, correos, comprobantes PDF y analíticas.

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

### Generar un diagrama del modelo

```bash
python manage.py graph_models core -o core/models.png
```

Este comando también requiere Graphviz instalado en el sistema.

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
| `/flow/return/` | Retorno de la prueba de Flow Sandbox |
| `/flow/callback/` | Callback de prueba de Flow Sandbox |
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

1. El usuario navega el catálogo y agrega libros al carrito, conservado en `localStorage`.
2. El usuario inicia sesión y completa sus datos personales.
3. Selecciona o crea una dirección de despacho.
4. El sistema obtiene la dirección seleccionada, el costo de envío y los cupones disponibles.
5. Se crea un pedido con estado `created`.
6. En la integración normal, Django firma la solicitud y la envía a Flow Sandbox; en modo `FLOW_MOCK`, solo simula la creación del pedido.
7. El flujo de Sandbox devuelve el resultado de prueba; no se procesa dinero real ni hay cobros productivos.
8. El retorno o callback consulta el estado de la prueba.
9. Si Sandbox confirma `paid`, se actualiza el stock y se registra el cupón.
10. Se envían la boleta PDF y el correo de estado inicial.
11. El administrador actualiza el seguimiento y el usuario puede revisar el pedido.

## Notas de seguridad y entorno

- No subas `.env` ni secretos al repositorio. Rota cualquier clave que se haya expuesto.
- En despliegues configurados como producción, usa `DJANGO_ENV=production` para que `DEBUG=False` y se activen los ajustes HTTPS y cookies seguras.
- Mantén `FLOW_BASE_URL` y las credenciales en Flow Sandbox; el proyecto no procesa pagos reales ni dinero en producción.
- Flow construye las URL de retorno y callback desde la solicitud. Para pruebas externas, el sitio debe ser accesible mediante HTTPS.
