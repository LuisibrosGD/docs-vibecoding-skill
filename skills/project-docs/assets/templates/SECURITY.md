# Seguridad

Qué se protege y quién puede hacer qué.

## 01 Quién entra
<!-- Método de login y duración de la sesión. Si no hay cuentas, una línea que lo diga. -->
- 

## 02 Secretos
<!-- Dónde viven las claves y qué nunca va al repositorio ni al navegador. -->
- Claves en variables de entorno
- El archivo de variables de entorno no se sube al repositorio
- 

## 03 Quién puede qué
<!-- Matriz de roles. Los roles son los del PRD (sección 03). -->
| Rol | Ve | Cambia | Borra |
|---|---|---|---|
|  |  |  |  |

## 04 Lo que entra
<!-- Reglas para datos que llegan desde fuera: validación, límites de intentos, tipos y tamaños de archivos. -->
- Validación en el servidor
- 

## 05 Nunca en los registros
<!-- Datos que jamás deben aparecer en logs ni mensajes de error. -->
- 

## 06 Antes de publicar
<!-- Lista de comprobación previa al despliegue. -->
- [ ] Rutas privadas exigen login
- [ ] Nadie ve datos de otro usuario
- [ ] Sin claves en el código
- [ ] Los errores no muestran detalles internos
