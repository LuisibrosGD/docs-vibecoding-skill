# Arquitectura

Cómo funciona por dentro y dónde va cada cosa.

## 01 La foto
<!-- Diagrama de una línea con las piezas del sistema y sus conexiones, en texto. Incluye servicios externos. -->
```
[Cliente] -> [Servidor/API] -> [Base de datos]
                 |-> [Servicio externo]
```

## 02 Tecnología elegida
<!-- Solo el stack confirmado por el usuario. Una fila por capa; elimina las que no apliquen. -->
| Capa | Tecnología |
|---|---|
| Frontend |  |
| Backend |  |
| Base de datos |  |
| Login |  |
| Servicios externos |  |
| Hosting |  |

## 03 Carpetas
<!-- Árbol de carpetas con una descripción corta de cada una. Debe corresponder al stack. -->
```
src/
├── 
```

## 04 Así viaja una acción principal
<!-- El flujo de la acción más importante del producto, paso a paso, de la petición a la respuesta. -->
`Paso 1` → `Paso 2` → `Paso 3` → `Respuesta`

## 05 Reglas de convivencia
<!-- Qué capa puede hablar con cuál. Dónde vive la lógica de negocio. Reglas que la IA no debe romper. -->
- 

## 06 Si algo se cae
<!-- Para cada servicio externo o dependencia: qué hace el sistema cuando falla. -->
| Falla | Qué hace el sistema |
|---|---|
|  |  |
