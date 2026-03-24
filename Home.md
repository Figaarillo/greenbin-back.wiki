# 🧠 GreenBin Backend — Wiki

Bienvenido a la Wiki del backend de GreenBin.

Este espacio está pensado para explicar **cómo y por qué está diseñado el sistema**, no solo cómo usarlo.
Para documentación técnica detallada (endpoints, setup, etc.), ver el directorio `/docs` del repositorio.

---

# 🚀 Propósito del Proyecto

GreenBin es un backend diseñado con foco en:

* Escalabilidad
* Mantenibilidad a largo plazo
* Bajo acoplamiento entre componentes
* Claridad en la lógica de negocio

---

# 🏗️ Arquitectura

El proyecto sigue una arquitectura basada en principios de:

* Clean Architecture
* Hexagonal Architecture (Ports & Adapters)

## Capas principales

### 1. Domain

Contiene la lógica de negocio pura.

* Entidades
* Value Objects
* Reglas de negocio
* Errores de dominio

🔒 No depende de ninguna otra capa.

---

### 2. Application

Orquesta los casos de uso del sistema.

* Use cases
* Interfaces (ports)
* Coordinación entre dominio e infraestructura

⚠️ No conoce frameworks ni detalles técnicos externos.

---

### 3. Infrastructure

Implementaciones concretas.

* Base de datos
* JWT
* Logging
* Servicios externos

🔌 Implementa interfaces definidas en Application.

---

### 4. Interfaces (Controllers)

Punto de entrada al sistema.

* HTTP (Fastify)
* Validación de inputs
* Mapping de requests/responses

---

# 🔄 Flujo de una request

```text
HTTP Request
   ↓
Controller
   ↓
Use Case (Application)
   ↓
Domain
   ↓
Repository Interface
   ↓
Infrastructure Implementation
   ↓
Response
```

---

# 🎯 Principios clave

## 1. Inversión de dependencias

Las capas internas no dependen de las externas.

---

## 2. Separación de responsabilidades

Cada capa tiene un propósito claro.

---

## 3. Dominio primero

La lógica de negocio no está contaminada por detalles técnicos.

---

## 4. Framework agnostic

El sistema no depende de Fastify, JWT u otras librerías.

---

# 🧩 Cómo navegar esta Wiki

* 📐 Architecture → Explicaciones más profundas de diseño
* 🔐 Authentication Flow → Cómo funciona JWT
* ⚠️ Error Handling → Estrategia de errores
* 🧪 Testing → Cómo se testea el sistema
* ➕ How to add a feature → Guía paso a paso

---

# 📚 Documentación adicional

* Documentación técnica → `/docs`
* API → Swagger (si está habilitado)

---

# ⚠️ Notas importantes

* No mezclar lógica de negocio con infraestructura
* No usar DTOs dentro del dominio
* Evitar acoplamientos innecesarios

---

# 🧭 Estado del proyecto

Este proyecto está en evolución continua.
Las decisiones de arquitectura pueden cambiar si se identifican mejoras claras.

---
