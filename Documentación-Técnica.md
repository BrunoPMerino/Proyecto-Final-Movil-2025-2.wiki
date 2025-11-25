# Comida Sabana App - Documentación Técnica

Esta wiki proporciona una visión general técnica detallada del proyecto Comida Sabana App, una aplicación móvil desarrollada en React Native (Expo) para la gestión de pedidos y consultas en la Universidad de La Sabana.

## Arquitectura del Proyecto

El proyecto sigue una arquitectura basada en Expo Router, con una estructura modular que separa la lógica de negocio, la UI y la gestión de estado.

## Componentes Principales

### 1. Sistema de Autenticación (AuthContext)

Maneja el ciclo de vida de la sesión del usuario utilizando Supabase Auth.

- Persistencia: Guarda sesión entre reinicios usando AsyncStorage.
- Seguridad: Protege rutas y gestiona tokens.
- Funciones principales: login, logout, signUp, resetPassword.

### 2. Catálogo de Productos (HomeCatalogoScreen y DataContext)

El corazón de la experiencia del usuario.

- Carga de Datos: Obtiene productos y sucursales desde Supabase.
- Clima en Tiempo Real: API de Open-Meteo  
  - Lat: 4.8619  
  - Lon: -74.0325
- Filtrado Inteligente: Búsqueda por texto y categorías dinámicas.
- Optimización: Renderizado eficiente con BranchProductsView.

### 3. Gestión de Pedidos (OrderContext y CartContext)

Control completo del flujo de compra.

- Carrito: Manejo de items, cantidades y totales.
- Creación de Pedidos: OrderContext → ordersApi → BD.
- Validación de Stock: Verificación en tiempo real desde product_branches.
- Tiempo Real: Suscripción a cambios de órdenes (Supabase Realtime).

### 4. Asistente Virtual (ChatbotScreen)

Asistente potenciado por Google Gemini.

- Contexto del Menú: La IA recibe el menú real para recomendaciones.
- Historial Persistente: Guardado en chat_messages y cache local.
- Interfaz Rica: Soporte para Markdown en respuestas.

### 5. Detalles de Sucursal (BranchDetailsCard)

Componente interactivo para mostrar información de puntos de venta.

- Animaciones: Usando Animated API.
- Navegación: Integración con Google Maps.

## Flujo de Datos

1. Inicio de Sesión: AuthContext almacena la sesión.
2. Carga Inicial: DataContext trae sucursales, productos y categorías.
3. Selección: El usuario agrega items al carrito (CartContext).
4. Checkout:  
   - Verificación de stock  
   - Creación de pedido  
   - Descuento de inventario
5. Seguimiento: OrderContext escucha actualizaciones en tiempo real.

## Tecnologías Utilizadas

- Frontend: React Native, Expo, TypeScript  
- Backend: Supabase (PostgreSQL, Auth, Realtime, Storage)  
- IA: Google Gemini API  
- Mapas: React Native Maps / Google Maps Linking  
- Estilos: StyleSheet nativo

## Guía de Estilo de Código

- Tipado Fuerte: Interfaces para Product, Branch, User, Order.
- JSDoc: Documentación clara en funciones y componentes.
- Hooks Funcionales: useState, useEffect, useContext, useCallback.
- Errores Controlados: Uso consistente de try/catch.

## Base de Datos (Supabase)

Tablas principales:

- users: Información de perfil extendida  
- products: Catálogo de productos  
- branches: Sucursales  
- product_branches: Disponibilidad y stock por sucursal  
- orders: Encabezado de pedidos  
- order_items: Detalle de pedidos  
- chat_messages: Historial del chatbot
