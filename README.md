# Portal_DD
Plataforma Depression Detect

## Requisitos
- Python 3.12 o superior (Django 6.x no funciona con versiones anteriores)
- `pip install -r requirements.txt`

## Desarrollo local
```bash
DJANGO_DEBUG=True python manage.py migrate
DJANGO_DEBUG=True python manage.py runserver
```
En PowerShell: `$env:DJANGO_DEBUG="True"; python manage.py runserver`

## Producción (PythonAnywhere)
1. Definir la variable de entorno `DJANGO_SECRET_KEY` (por ejemplo en el archivo WSGI) con una clave nueva:
   `python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"`
2. No definir `DJANGO_DEBUG` (DEBUG queda desactivado).
3. Generar los estáticos: `python manage.py collectstatic --noinput` (la carpeta `static/` ya no se versiona).
4. En la pestaña *Web*, mapear `/static/` → `<proyecto>/static` y `/media/` → `<proyecto>/media`.
