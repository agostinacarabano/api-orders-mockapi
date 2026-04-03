# API REST de Pedidos 📦

Proyecto de práctica para aprender a trabajar con APIs REST utilizando MockAPI y Postman.

## 🛠️ Herramientas utilizadas
- **MockAPI** - Simulación de una API REST
- **Postman** - Testing de endpoints HTTP

## 📋 Descripción
Se diseñó una API para gestionar pedidos con la siguiente estructura de datos:

- **OrderID** - Identificador del pedido
- **Address** - Dirección de entrega
- **Status** - Estado del pedido
- **Articles** - Lista de artículos del pedido, cada uno con:
  - Name - Nombre del artículo
  - Quantity - Cantidad
  - Dangerous - Indica si es un artículo peligroso

## 🚀 Endpoints
| Método | URL | Descripción |
|--------|-----|-------------|
| POST | /orders | Crear un nuevo pedido |
| GET | /orders | Obtener todos los pedidos |

## ✅ Aprendizajes
- Diseño de estructuras de datos en JSON
- Configuración de recursos en MockAPI
- Envío de requests HTTP con Postman (POST)
- Interpretación de códigos de respuesta HTTP (201 Created)
