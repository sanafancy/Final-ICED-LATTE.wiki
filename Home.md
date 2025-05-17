# Gestión del Proyecto

## Autores
- Dacil Naomi Jara
- TingTing Xu
- Ingrid Niveiro
- Zineb El ouaazizi

## Contenido
1. [Introducción](#introducción)
2. [Características y Requisitos del Sistema](#características-y-requisitos-del-sistema)
3. [Planificación](#planificación)

## Introducción
Este documento presenta la gestión y desarrollo del software que estamos implementando en nuestra empresa. El software desarrollado es una plataforma integral para la gestión de pedidos y entregas de comida a domicilio, permitiendo la interacción entre clientes, restaurantes y repartidores. Su propósito es optimizar la experiencia de compra y entrega de pedidos, automatizando procesos clave para mayor eficiencia.

Nuestro equipo de cuatro personas trabaja en la misma organización, aplicando la metodología ágil Scrum con sprints semanales. La organización de tareas se gestiona mediante Notion y GitHub, donde estructuramos el flujo de trabajo en un tablero Kanban y gestionamos el código en un repositorio compartido.

## Características y Requisitos del Sistema

### Usuarios Anónimos
- Pueden explorar los restaurantes disponibles sin necesidad de autenticarse.
- Pueden registrarse como cliente, repartidor o restaurante.

### Restaurante
- Registro y autenticación en el sistema para la gestión del negocio.
- Creación, modificación y administración del menú en tiempo real.
- Actualización de precios y disponibilidad de productos.
- Recepción automática de pedidos y actualización del estado del pedido.
- Historial de pedidos con estadísticas de ventas y desempeño.

### Cliente
- Registro y autenticación en la plataforma.
- Exploración de restaurantes y búsqueda avanzada con filtros.
- Selección de menús y realización de pedidos con diferentes métodos de pago.
- Opción de marcar restaurantes como favoritos.
- Seguimiento en tiempo real del estado de su pedido.
- Notificaciones en tiempo real sobre el estado de su pedido.
- Historial de pedidos y posibilidad de repetir compras anteriores.

### Repartidor
- Registro y autenticación en la plataforma.
- Recepción de notificaciones de nuevos pedidos asignados.
- Visualización de ruta optimizada para recoger y entregar los pedidos.
- Registro de la recogida y entrega del pedido en el sistema.
- Historial de entregas con métricas de desempeño y eficiencia.
- Sistema de ranking basado en velocidad y precisión de las entregas.

## Planificación

### Metodología Utilizada
Implementamos Scrum con sprints semanales para mantener un desarrollo ágil y flexible. Las ventajas que nos aporta esta metodología son:
- **Iteraciones cortas**: Revisiones constantes para ajustes rápidos y validaciones tempranas.
- **Planificación adaptativa**: Definición de objetivos antes de cada sprint.
- **Monitoreo continuo**: Evaluación y optimización al final de cada iteración.

### Cronología
Utilizamos Notion y Github para organizar y gestionar las tareas. Nuestro flujo de trabajo está estructurado en un tablero Kanban con las siguientes columnas:

- **Sin empezar**: Tareas que aún no han sido iniciadas.
- **En desarrollo**: Tareas en las que se está trabajando activamente.
- **En pruebas**: Tareas completadas que están en fase de prueba.
- **Revisando**: Elementos en validación antes de ser aprobadas.
- **Hecho**: Funcionalidades finalizadas y aprobadas.

### Sprints

#### Sprint 1: 05/03/2025 - 15/03/2025
![image](https://github.com/user-attachments/assets/afee41fd-2a14-46e0-8b82-f05a54e0f7e2)
![image](https://github.com/user-attachments/assets/18b71a0d-e003-4b2b-9b15-1424f8d2f2c8)
Al final del sprint nos ha quedado el Kanban así:
![image](https://github.com/user-attachments/assets/4ee6dd71-4084-49e5-a2e4-b179bc5555fb)

- El sonar se quedó en desarrollo por haber problemas en la versión de Github.
- Este sprint ha durado 2 horas porque tuvimos que solucionar problemas con los commits.
- **Asistencia**: Completa.

#### Sprint 2: 15/03/2025 – 25/03/2025
![image](https://github.com/user-attachments/assets/ccf0f84a-8255-4d6d-a1fb-1ed233a4a11e)
![image](https://github.com/user-attachments/assets/dd58504a-43dc-4a3e-9280-8ae2d627a608)
- En este sprint nos hemos enfrentado al problema de que, al intentar marcar un restaurante como favorito, no aparece el icono que indica que el restaurante está en la lista de favoritos.
- **Asistencia**: Completa.

#### Sprint 3: 25/03/2025 – 04/04/2025
![image](https://github.com/user-attachments/assets/2cf5f7c4-70a5-4290-9a20-09340026a39d)
- En la rama marcar favorito hemos desarrollado una parte de función mientras que la otra teníamos el mismo conflicto del sprint anterior por eso la hemos dejado al final puesto que no va a afectar el flujo del más desarrollo.
- Hemos fusionado las funcionalidades modificar carta con crear menú, y para el final de este sprint tendremos un 95% de ambas ramas.

![image](https://github.com/user-attachments/assets/730dd3f1-0033-4d48-9239-b79fbbe98f7d)
- La dirección que hemos implementado es la del restaurante.
- En este mid sprint hemos discutido el desarrollo de las tareas asignadas al principio del sprint.

![image](https://github.com/user-attachments/assets/43428d2e-b6b3-49bf-89c0-1a6e056a801f)


#### Sprint 4: 04/04/2025- 14/04/2025
![image](https://github.com/user-attachments/assets/2431fd91-01ec-4077-b6b9-81ce5beb54b9)

- En la rama de CrearPago se crean los objetos necesarios, además se crea el servicio crearEntrega().
- Se crea la rama AsignarRepartidor basado en las instrucciones indicadas, creando el servicio notificarRepartidor(), además del servicio notificarEntrega() del pedido.

- Duración: 55 min 
- Asistencia completa

![image](https://github.com/user-attachments/assets/e1deef6a-6a1e-4342-899c-7811d5777aec)

- Duración: 24 min
- Asistencia completa

Al final del sprint se queda así el Kanban

![image](https://github.com/user-attachments/assets/02b0886f-dc7e-43b8-a19c-7884ae166aa2)


### Sprint 5: 15/04/2025 – 26/04/2025
![image](https://github.com/user-attachments/assets/b28833c4-739b-4534-be1c-e8e4b76cbef2)

- En este midsprint no hemos logrado avanzar la parte del funcionamiento de las entidades planteadas al principio del sprint, por eso la reunión duró 23 min y fue para discutir lo que hay que avanzar para el final del sprint.

![image](https://github.com/user-attachments/assets/fdcfa99d-28a4-46e9-a5b8-31175fc13d63)

- Fin del Sprint
![image](https://github.com/user-attachments/assets/e9286440-a022-4574-bf99-72fbf0d8820f)


### Sprint 6: 26/04/2025 – 06/05/2025
![image](https://github.com/user-attachments/assets/ba3074a1-4c9a-46a8-830b-d1633bcfd48b)
![image](https://github.com/user-attachments/assets/34435243-554f-4f33-baf5-c6d9a9a65a70)


### Sprint 7: 06/05/2025 – 16/05/2025
![image](https://github.com/user-attachments/assets/3a188725-5a6f-469d-bb00-ad8ea40b6b96)
![image](https://github.com/user-attachments/assets/3a9734f9-8c76-4f43-96f8-1fafd7c01548)

---

**Entidad Colaboradora:** UCLM - Universidad Castilla la Mancha
