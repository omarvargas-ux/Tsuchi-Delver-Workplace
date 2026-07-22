# Motor de bases de datos relacional para ECS en godot engine (v0.1-PoC)

**Idiomas / Languages:** [English](../../README.md) | **Español** | [日本語](../ja/README.ja.md)
**Docs:** [Documentación Extendida](./extended.es.md) | [Changelog](./CHANGELOG.es.md)

---

> **Resumen:** Sistema de gestión de datos relacional en memoria RAM nativo en GDScript, diseñado como el motor de almacenamiento desacoplado para un sistema ECS (Entity Component System). Permite composición plana de componentes/entidades y actúa como capa intermedia entre un cliente de videojuego (Godot) y un control administrativo (Laravel)..

---

## Ficha tecnica y restricciones de hardware

| Parametro | Especificacion |
| :--- | :--- |
| **Entorno de Ejecucion** | Godot Engine (GDScript) |
| **Limite Hardware CPU** | $2C / 2T$ (2 Núcleos / 2 Hilos) |
| **Asignacion Hilo 1 (Main)** | Rendimiento visual, Renderizado y Gameplay |
| **Asignación Hilo 2 (DB Query)** | Motor de procesamiento de datos en RAM |
| **Arquitectura de Memoria** | Singleton Global (Entornos `Static` y `Dynamic`) |

---

## Estructura de Memoria RAM

El sistema organiza los diccionarios en dos dominios lógicos estrictos:

1. **`Static` (Inmutable):** Registro maestro de configuración (Estadísticas base, fórmulas y constantes).
2. **`Dynamic` (Volátil/Relacional):** Estado del juego en tiempo real (Vida, posiciones, configuraciones).

## Modelo Relacional Para ECS

Dentro de su entorno todas las tablas estan organizadas al mismo nivel, por lo que estas se relacionan mediante conexiones usando sus id como coordenadas de posicion.

```text
REGISTRO DE ENTIDAD: Mochila
[Tabla: containers / Registro: "bag_military_01"]
├── Columns (Obligatorias del contenedor): { parent_id:player_01 }
└── fk_data (Punteros Relacionales Planos):
    └── "grids": ["grid_hotbar_01_p_01", "grid_prinicipal_p_01", ...]

REGISTRO DE COMPONENTE: Hotbar
[Tabla: Grids / Registro: "grid_hotbar_01_p_01"]
├── Colums: { size:int, type:String }
└── fk_data
    └── "slots": ["slot_01_grid_01_p_01","slot_02_grid_01_p_01"...]

REGISTRO DE COMPONENTE: Slot
[Tabla: Grids / Registro: "slot_01_grid_01_p_01"]
├── Colums: { "item":item_id_1, "filters":["item_id_1","item_id_2"...] }
└── fk_data
    └── (Componentes opcionales del slot)
```


### Jerarquía y Estructura del Registro

* **Nivel de Anidación Estricto (Máximo 2 niveles):** `DataBase -> Scope -> TableName`
* **Contrato de Registro:** `IDKey -> Payload {IDKey, Columnas_Fijas, Diccionarios_Dinamicos}`
* **Identificador Único (`data_pk`):**
  * `self`: Dirección absoluta del registro (`scope`, `table_name`, `self_id`).
  * `parent`: Puntero relacional inverso al contenedor superior. Si es `null`, la entidad es autónoma.

---

## Flujo de Comunicacion (Patron CQRS)

El núcleo aísla el estado en RAM mediante una arquitectura de comandos desacoplada:

```text
[CLIENTE / VISTA] 
       │ (1. Emisión de comando plano + transaction_id)
       ▼
[INTÉRPRETE] ──► (2. Sanitización y validación sintáctica)
       │
       ▼
[LÓGICA ECS] ──► (3. Aplicación de reglas de negocio)
       │
       ▼
[API CENTRAL] ──► (4. Mutación atómica en BD en RAM)
       │
       ▼
[SERIALIZADOR] ──► (5. Generación de Dataset Delta de solo lectura)
       │
       ▼
[CLIENTE] ◄── (6. Actualización reactiva de estado)
```