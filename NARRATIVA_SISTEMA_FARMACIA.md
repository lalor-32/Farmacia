# Narrativa: Sistema de Gestión Integral de Farmacia

## 1. Introducción

El presente documento describe la narrativa completa del **Sistema de Gestión Integral de Farmacia**, un software empresarial diseñado para automatizar y optimizar los procesos operacionales de una farmacia comercial. Este sistema aborda los desafíos modernos del sector farmacéutico, que incluyen la necesidad de mantener control riguroso sobre medicamentos regulados, garantizar la seguridad del cliente, optimizar el inventario y proporcionar reportes precisos para la toma de decisiones gerenciales.

La farmacia es un establecimiento de salud que requiere cumplir con normativas gubernamentales estrictas, especialmente en lo que respecta a medicamentos controlados o de venta con prescripción médica. La implementación de un sistema computarizado integral permite reducir errores operacionales, mejorar la eficiencia del personal y garantizar compliance normativo.

---

## 2. Descripción del Problema

### 2.1 Contexto General

Se requiere desarrollar un sistema de gestión integral para una farmacia que permita automatizar completamente los procesos clave operacionales: venta de medicamentos, gestión de inventario, control y validación de recetas médicas, gestión de clientes, y generación de reportes de desempeño de vendedores. 

El negocio farmacéutico presenta desafíos particulares:

- **Regulación normativa**: Los medicamentos controlados (antibióticos, antihistamínicos, etc.) solo pueden venderse con prescripción médica válida, según regulaciones sanitarias vigentes.
- **Seguridad del paciente**: La venta incorrecta de medicamentos puede impactar negativamente la salud de los clientes.
- **Control de inventario**: Es crítico mantener niveles adecuados de stock para evitar desabastecimientos o sobrestock.
- **Trazabilidad**: Especialmente importante para medicamentos controlados, debe existir registro completo de quién vende, a quién, qué medicamento y con qué autorización.
- **Gestión comercial**: El seguimiento de vendas por empleado permite evaluar desempeño y calcular comisiones de manera justa.

### 2.2 Problemas Específicos a Resolver

1. **Ventas inadecuadas de medicamentos controlados**: Sin un sistema, es fácil que un vendedor venda medicamentos regulados sin validar receta médica, violando normas.
2. **Pérdida de control de inventario**: El stock puede quedar desactualizado, llevando a desabastecimientos o acumulación innecesaria de productos.
3. **Falta de trazabilidad**: Sin registros centralizados, es difícil rastrear quién vendió qué medicamento y cuándo.
4. **Reportes manuales y propensos a errores**: Los gerentes no tienen información en tiempo real sobre ventas y desempeño de vendedores.
5. **Gestión de recetas desorganizada**: Recetas en papel se pueden perder, duplicar o falsificar.
6. **Imposibilidad de calcular comisiones automáticamente**: Las comisiones de vendedores deben calcularse manualmente, generando disputas.

### 2.3 Objetivos del Sistema

El sistema debe:
- Garantizar que medicamentos controlados solo se vendan con receta médica válida y verificada.
- Mantener actualizado el inventario en tiempo real tras cada transacción.
- Registrar todas las transacciones con trazabilidad completa (quién, qué, cuándo, a quién).
- Generar reportes de ventas automáticos por vendedor y período.
- Calcular comisiones de vendedores basándose en ventas reales.
- Proporcionar alertas cuando el stock de medicamentos caiga por debajo de niveles mínimos.
- Permitir búsqueda rápida de medicamentos por nombre o código.
- Facilitar la gestión de clientes y su historial de compras.

---

## 3. Entidades de Datos del Sistema

| Entidad | Descripción | Atributos Clave |
|---------|-------------|-----------------|
| **Cliente** | Persona que compra medicamentos en la farmacia | ID Cliente, Nombre Completo, Teléfono, Email, Dirección Completa, Fecha Registro, Estado (Activo/Inactivo) |
| **Medicamento** | Producto disponible en la farmacia | ID Medicamento, Nombre Comercial, Nombre Genérico, Descripción, Principio Activo, Dosis, Presentación, Precio Unitario, Precio Mayorista, Stock Actual, Requiere Receta (Sí/No), Tipo (Controlado/Normal), Laboratorio, Fecha Vencimiento, Código de Barras |
| **Receta** | Documento médico que autoriza la compra de medicamentos controlados | ID Receta, ID Cliente, Fecha Emisión, Médico (Nombre y Cédula), Especialidad Médica, Hospital/Clínica, Medicamentos Autorizados (lista), Dosis Prescrita, Validez en Días, Cantidad de Tomas Autorizadas, Estado (Activa/Utilizada/Vencida) |
| **Venta** | Registro de transacción de compra | ID Venta, ID Cliente, Fecha Venta, Hora, Monto Total, Impuesto, Descuento Aplicado, Monto Neto, ID Vendedor, Método Pago (Efectivo/Tarjeta/Crédito), Estado (Completada/Devuelta), Número Recibo |
| **Detalle de Venta** | Detalles de cada medicamento en una venta | ID Detalle, ID Venta, ID Medicamento, ID Receta (si aplica), Cantidad, Precio Unitario, Subtotal, Descuento Línea, Lote del Medicamento, Fecha Vencimiento Medicamento |
| **Vendedor** | Empleado de la farmacia | ID Vendedor, Nombre Completo, Email, Teléfono, Puesto (Vendedor/Gerente/Farmacéutico), Porcentaje Comisión, Salario Base, Fecha Ingreso, Estado (Activo/Inactivo), Número Identificación |
| **Inventario** | Control detallado de stock de medicamentos | ID Inventario, ID Medicamento, Cantidad Disponible, Cantidad Mínima, Cantidad Máxima, Cantidad en Tránsito, Ubicación en Bodega, Última Actualización, Responsable |
| **Reporte de Ventas** | Resumen integral de ventas por vendedor y período | ID Reporte, ID Vendedor, Fecha Inicio, Fecha Fin, Total Bruto Vendido, Total Impuesto, Total Neto, Cantidad Transacciones, Comisión Calculada, Medicamentos Más Vendidos, Clientes Atendidos Únicos |
| **Alerta de Inventario** | Notificaciones automáticas de stock bajo o vencimiento próximo | ID Alerta, ID Medicamento, Tipo Alerta (Stock Bajo/Próximo a Vencer), Cantidad Actual, Fecha Generación, Estado (Pendiente/Revisado/Resuelto), Responsable |
| **Auditoría** | Registro de todas las acciones en medicamentos controlados | ID Auditoría, ID Usuario, Tipo Acción (Venta/Devolucion/Consulta), ID Medicamento, ID Receta, Fecha Hora, Detalles Acción, Dirección IP |

### 3.1 Especificaciones de Atributos Críticos

- **Medicamentos Controlados**: Los medicamentos clasificados como "Controlados" requieren obligatoriamente receta médica válida. Ejemplos: antibióticos fuertes, ansiolíticos, antihistamínicos de segunda generación.
- **Validez de Receta**: Una receta tiene validez máxima de 30 días desde su emisión. Pasado este período, requiere renovación médica.
- **Stock Mínimo y Máximo**: El stock mínimo es el nivel en el que se debe generar una alerta de reposición. El stock máximo define la capacidad de bodega.
- **Comisión de Vendedor**: Se calcula como: Total Vendido en el Período × (% Comisión / 100). Puede variar si hay devoluciones.

---

## 4. Requisitos Funcionales del Sistema

### 4.1 Módulo de Ventas

**RF-01**: El sistema debe permitir registrar la venta de medicamentos sin receta cuando el producto no la requiere.
- El vendedor busca el medicamento por nombre o código de barras.
- El sistema valida disponibilidad en stock.
- Se registra la cantidad, precio y cliente.
- Se actualiza automáticamente el inventario.

**RF-02**: El sistema debe validar recetas médicas antes de autorizar la venta de medicamentos controlados.
- La receta debe ingresarse por ID o código.
- El sistema verifica que la receta esté vigente (máximo 30 días desde emisión).
- Valida que el medicamento solicitado esté autorizado en la receta.
- Registra la cantidad dispensada en la receta para evitar sobre-dispensación.

**RF-03**: El sistema debe permitir devolver medicamentos y deshacer ventas.
- Se permite devolver medicamentos dentro de 7 días de la compra.
- El inventario se incrementa nuevamente.
- Se registra el motivo de la devolución.
- Se recalcula la comisión del vendedor si es necesario.

### 4.2 Módulo de Inventario

**RF-04**: El sistema debe mantener actualizado el inventario en tiempo real.
- Cada venta reduce automáticamente el stock.
- Cada recepción de mercadería incrementa el stock.
- Se registra la fecha de último movimiento.

**RF-05**: El sistema debe generar alertas cuando el stock cae por debajo del mínimo.
- Alerta automática diaria o cada hora.
- Notificación visible en el panel de gerencia.
- Posibilidad de crear orden de compra directamente desde la alerta.

**RF-06**: El sistema debe alertar sobre medicamentos próximos a vencer.
- Alertas cuando la fecha de vencimiento es menor a 30 días.
- Permite separar estos medicamentos para promociones o devolución a proveedor.

### 4.3 Módulo de Clientes y Recetas

**RF-07**: El sistema debe mantener un registro de clientes con su historial.
- Búsqueda por nombre, teléfono o cédula.
- Visualización de compras previas.
- Facilita servicio al cliente personalizado.

**RF-08**: El sistema debe gestionar recetas médicas.
- Registro de nueva receta por profesional médico autorizado.
- Validación de formato y datos básicos.
- Seguimiento de recetas utilizadas vs. disponibles.

### 4.4 Módulo de Reportes

**RF-09**: El sistema debe generar reportes de ventas diarias por vendedor.
- Resumen de transacciones completadas.
- Monto total vendido.
- Comisión calculada automáticamente.
- Exportación a Excel/PDF.

**RF-10**: El sistema debe generar reportes de inventario.
- Estado actual de stock de todos los medicamentos.
- Medicamentos en alerta.
- Medicamentos próximos a vencer.
- Valor total de inventario.

---

## 5. Requisitos No Funcionales

- **Rendimiento**: El sistema debe responder en menos de 2 segundos para búsquedas de medicamentos.
- **Disponibilidad**: El sistema debe estar disponible 24/7 con máximo 99.5% de uptime.
- **Seguridad**: Acceso basado en roles (Vendedor, Farmacéutico, Gerente). Encriptación de datos sensibles.
- **Auditoría**: Toda operación con medicamentos controlados debe quedar registrada con usuario, fecha y hora.
- **Escalabilidad**: El sistema debe soportar hasta 100 sucursales.
- **Compatibilidad**: Interfaz en navegador web y aplicación móvil para consultas.

---

## 6. Reglas de Negocio

**RN-01**: No se puede vender medicamento controlado sin receta válida.
**RN-02**: Una receta válida expira 30 días después de su emisión.
**RN-03**: Una receta no puede dispensar más medicamento que el autorizado.
**RN-04**: Toda venta de medicamento controlado debe quedar registrada en auditoría.
**RN-05**: El inventario debe ser consistente: no puede haber venta sin stock disponible.
**RN-06**: La comisión solo se calcula sobre ventas completadas, no sobre devoluciones.
**RN-07**: Los clientes menores de 18 años no pueden comprar medicamentos de venta restringida sin tutor.
**RN-08**: Medicamentos con lote vencido no pueden venderse bajo ninguna circunstancia.

---

## 7. Casos de Uso - Diagramas de Secuencia

### Caso de Uso 01: Venta de Medicamento sin Receta

| Elemento | Descripción |
|----------|-------------|
| **Identificador** | UC-01 |
| **Nombre** | Venta de Medicamento de Venta Libre |
| **Actor Principal** | Vendedor |
| **Actor Secundario** | Cliente, Sistema, Base de Datos |
| **Precondición** | El cliente está presente en la farmacia, el medicamento está disponible en inventario y NO requiere receta médica |
| **Descripción** | Un cliente compra un medicamento de venta libre (sin receta requerida), como analgésicos simples, vitaminas o antigripales comunes |
| **Postcondición** | El inventario se actualiza, la venta se registra completamente, se genera recibo y el cliente recibe el medicamento |

```mermaid
sequenceDiagram
    participant Cliente
    participant Vendedor
    participant Sistema
    participant BaseDatos

    Cliente->>Vendedor: Solicita medicamento (nombre/descripción)
    Vendedor->>Sistema: Busca medicamento en catálogo
    Sistema->>BaseDatos: Consultar medicamento (nombre)
    BaseDatos-->>Sistema: Medicamento encontrado (precio, stock, requiere_receta=No)

    alt Medicamento disponible y no requiere receta
        Sistema-->>Vendedor: Muestra precio y stock disponible
        Vendedor->>Cliente: Informa precio: $XX.XX y cantidad disponible
        Cliente->>Vendedor: Confirma compra y cantidad
        Vendedor->>Sistema: Registra venta (ID Cliente, ID Medicamento, Cantidad, Vendedor)
        Sistema->>BaseDatos: Reducir stock del medicamento
        BaseDatos-->>Sistema: Stock actualizado
        Sistema->>BaseDatos: Crear registro de venta
        BaseDatos-->>Sistema: Venta registrada con ID único
        Sistema->>BaseDatos: Calcular impuesto (si aplica)
        BaseDatos-->>Sistema: Impuesto calculado
        Sistema-->>Vendedor: Compra completada, monto total: $XX.XX, impuesto: $Y.YY
        Vendedor->>Sistema: Genera recibo
        Sistema-->>Vendedor: Recibo generado con código único
        Vendedor->>Cliente: Entrega medicamento, recibo y vuelto
        Cliente->>Vendedor: Retira medicamento y recibo
    
    else Medicamento no disponible
        Sistema-->>Vendedor: "Stock agotado o medicamento no existe"
        Vendedor->>Cliente: Disculpe, el medicamento no está disponible actualmente
        Cliente->>Vendedor: ¿Puede encargar?
        Vendedor->>Sistema: Registra pedido especial
        Sistema->>BaseDatos: Guarda solicitud de cliente
        BaseDatos-->>Sistema: Pedido guardado
        Sistema-->>Vendedor: Se notificará al cliente cuando llegue
    end
```

---

### Caso de Uso 02: Venta de Medicamento Controlado con Validación de Receta

| Elemento | Descripción |
|----------|-------------|
| **Identificador** | UC-02 |
| **Nombre** | Venta de Medicamento Controlado con Receta Médica |
| **Actor Principal** | Vendedor |
| **Actor Secundario** | Cliente, Farmacéutico, Sistema, Base de Datos |
| **Precondición** | El cliente posee una receta médica válida, el medicamento requiere receta y está disponible en inventario |
| **Descripción** | Un cliente compra un medicamento controlado (antibiótico, ansiolítico, etc.) presentando una receta médica válida. El vendedor o farmacéutico valida que la receta sea legítima y vigente |
| **Postcondición** | La receta se marca como parcialmente utilizada, el inventario se actualiza, la venta se registra y se crea registro de auditoría |

```mermaid
sequenceDiagram
    participant Cliente
    participant Vendedor
    participant Farmacéutico
    participant Sistema
    participant BaseDatos

    Cliente->>Vendedor: Presenta receta médica y solicita medicamento controlado
    Vendedor->>Farmacéutico: Pasa receta para validación (si requiere farmacéutico)
    Farmacéutico->>Sistema: Ingresa datos de receta (ID Receta o manual)
    Sistema->>BaseDatos: Validar receta (ID Receta, fecha, médico)
    BaseDatos-->>Sistema: Receta encontrada con datos (fecha emisión, validez, médico, cédula médica)

    alt Receta válida y dentro de vigencia
        Sistema->>Sistema: Calcula días desde emisión: fechaActual - fechaEmisión
        
        alt Receta dentro de validez (≤30 días)
            Sistema->>BaseDatos: Consultar medicamentos autorizados en receta
            BaseDatos-->>Sistema: Medicamentos autorizados y dosis prescrita
            Sistema->>BaseDatos: Consultar stock del medicamento solicitado
            BaseDatos-->>Sistema: Stock disponible (cantidad y lotes)
            
            alt Stock suficiente y medicamento en receta
                Farmacéutico->>Cliente: Verifica cantidad solicitada vs. dosis
                Cliente->>Farmacéutico: Confirma cantidad y dosis
                Farmacéutico->>Sistema: Registra venta con ID Receta
                Sistema->>BaseDatos: Reducir stock medicamento
                BaseDatos-->>Sistema: Stock actualizado
                Sistema->>BaseDatos: Registrar en receta: medicamento dispensado, cantidad, fecha
                BaseDatos-->>Sistema: Receta actualizada
                Sistema->>BaseDatos: Crear registro de venta completo
                BaseDatos-->>Sistema: Venta registrada
                Sistema->>BaseDatos: Crear registro en auditoría (medicamento controlado)
                BaseDatos-->>Sistema: Auditoría registrada
                Sistema-->>Farmacéutico: Venta completada y validada
                Farmacéutico->>Cliente: Entrega medicamento, recibo, receta original
            
            else Stock insuficiente
                Sistema-->>Farmacéutico: "Stock insuficiente: disponible X, solicitado Y"
                Farmacéutico->>Cliente: Lo sentimos, no tenemos la cantidad completa disponible
                Cliente->>Farmacéutico: ¿Puedo llevar lo disponible?
                Farmacéutico->>Sistema: Registra venta parcial con nota
                Sistema->>BaseDatos: Actualiza stock y receta
                BaseDatos-->>Sistema: Guardado
            
            else Medicamento NO en receta
                Sistema-->>Farmacéutico: "Medicamento no autorizado en esta receta"
                Farmacéutico->>Cliente: El medicamento no está autorizado en su receta
            end
        
        else Receta vencida (>30 días)
            Sistema-->>Farmacéutico: "Receta vencida - requiere renovación médica"
            Farmacéutico->>Cliente: La receta ha expirado, debe obtener una nueva del médico
            Cliente->>Farmacéutico: ¿Cuándo vence?
            Farmacéutico->>Sistema: Muestra fecha de emisión y vencimiento
            Sistema-->>Farmacéutico: Emitida: DD/MM/YYYY, Vence: DD/MM/YYYY
        end
    
    else Receta no encontrada o inválida
        Sistema-->>Farmacéutico: "Receta no válida o no existe en el sistema"
        Farmacéutico->>Cliente: No podemos procesar esta receta - puede estar falsificada o no registrada
        Cliente->>Farmacéutico: ¿Qué puedo hacer?
        Farmacéutico->>Sistema: Registra intento de venta sospechosa
        Sistema->>BaseDatos: Guarda en log de seguridad
    end
```

---

### Caso de Uso 03: Generación de Reporte de Ventas Diarias por Vendedor

| Elemento | Descripción |
|----------|-------------|
| **Identificador** | UC-03 |
| **Nombre** | Generación de Reporte de Ventas con Comisión Calculada |
| **Actor Principal** | Gerente |
| **Actor Secundario** | Sistema, Base de Datos, Vendedor |
| **Precondición** | Existen ventas registradas en el sistema, el gerente requiere evaluar desempeño |
| **Descripción** | El gerente genera un reporte detallado de ventas de un vendedor específico para una fecha o período, incluyendo total de ventas, cantidad de transacciones, medicamentos más vendidos y comisión calculada |
| **Postcondición** | Se muestra el reporte con detalles completos, se guarda en la base de datos y se puede exportar |

```mermaid
sequenceDiagram
    participant Gerente
    participant Sistema
    participant BaseDatos
    participant Vendedor

    Gerente->>Sistema: Solicita reporte de ventas (ID Vendedor, Fecha o período)
    Sistema->>BaseDatos: Consultar todas las ventas (ID Vendedor, rango fechas)
    BaseDatos-->>Sistema: Lista de ventas encontradas con detalles

    alt Existen ventas en la fecha/período
        Sistema->>Sistema: Inicia procesamiento de ventas
        
        loop Para cada venta encontrada
            Sistema->>BaseDatos: Obtener monto total de venta + impuestos
            BaseDatos-->>Sistema: Monto bruto, impuesto, monto neto
            Sistema->>Sistema: Acumula: TotalBruto += monto, TransaccionesCount++
            Sistema->>BaseDatos: Obtener medicamentos vendidos en transacción
            BaseDatos-->>Sistema: Lista de medicamentos (nombre, cantidad, precio)
            Sistema->>Sistema: Actualiza conteo de medicamentos más vendidos
        end
        
        Sistema->>BaseDatos: Consultar porcentaje comisión del vendedor
        BaseDatos-->>Sistema: Porcentaje comisión (ej: 5%)
        Sistema->>Sistema: Calcula: Comisión = TotalNeto × (% Comisión / 100)
        
        Sistema->>BaseDatos: Consultar devoluciones en período (si existen)
        BaseDatos-->>Sistema: Total devuelto
        Sistema->>Sistema: Recalcula: Comisión -= (Devoluciones × % Comisión / 100)
        
        Sistema->>BaseDatos: Crear/guardar registro de reporte
        BaseDatos-->>Sistema: Reporte guardado con ID único
        Sistema-->>Gerente: Muestra reporte completo

        Gerente->>Sistema: Revisa reporte
        Gerente->>Gerente: Analiza - Total: $XXX.XX, Transacciones: N, Comisión: $XX.XX
        Gerente->>Gerente: Identifica medicamentos más vendidos
        Gerente->>Sistema: Exporta reporte a PDF/Excel
        Sistema->>Gerente: Archivo generado y descargado
        Gerente->>Vendedor: Notifica resultado de desempeño
    
    else Sin ventas en la fecha/período
        Sistema-->>Gerente: "Sin ventas registradas para esta fecha"
        Gerente->>Sistema: Intenta con otra fecha o período
    end
```

---

### Caso de Uso 04: Alerta Automática de Stock Bajo de Medicamento

| Elemento | Descripción |
|----------|-------------|
| **Identificador** | UC-04 |
| **Nombre** | Sistema de Alertas de Inventario Bajo |
| **Actor Principal** | Sistema (automático) |
| **Actor Secundario** | Gerente, Encargado de Compras, Base de Datos |
| **Precondición** | Existen medicamentos cuyo stock es igual o menor al stock mínimo establecido |
| **Descripción** | El sistema detecta automáticamente (cada hora) medicamentos con stock bajo y genera notificaciones al gerente |
| **Postcondición** | El gerente recibe notificación y puede crear orden de compra automáticamente |

```mermaid
sequenceDiagram
    participant Sistema
    participant BaseDatos
    participant Gerente
    participant Proveedor

    loop Cada hora (proceso automático)
        Sistema->>BaseDatos: Consultar inventario de medicamentos
        BaseDatos-->>Sistema: Lista de medicamentos con stock_actual y stock_mínimo
        
        Sistema->>Sistema: Para cada medicamento calcula: stock_actual ≤ stock_mínimo?
        
        alt Stock bajo detectado
            Sistema->>Sistema: Identifica medicamentos en alerta (puede ser múltiples)
            Sistema->>BaseDatos: Registrar alerta de stock bajo con timestamp
            BaseDatos-->>Sistema: Alerta registrada con ID único
            
            Sistema->>BaseDatos: Consultar historial de ventas (últimos 30 días)
            BaseDatos-->>Sistema: Velocidad de venta promedio
            Sistema->>Sistema: Calcula: días de stock = stock_actual / (ventas_promedio_diarias)
            
            alt Días de stock < 3 (crítico)
                Sistema->>Gerente: ⚠️ ALERTA CRÍTICA: Medicamento X con stock crítico
                Sistema->>BaseDatos: Registrar prioridad: CRÍTICA
                Gerente->>Sistema: Recibe notificación urgente
                Gerente->>Sistema: Confirma orden de compra urgente
            
            else Días de stock 3-7 (bajo)
                Sistema->>Gerente: ⚠️ ALERTA: Medicamento X con stock bajo
                Sistema->>BaseDatos: Registrar prioridad: NORMAL
                Gerente->>Sistema: Recibe notificación normal
            end
            
            Gerente->>Sistema: Visualiza detalles de alerta
            Gerente->>Sistema: Stock: 5 unidades, Mínimo: 10, Velocidad: 2 unid/día
            Gerente->>Sistema: Crea orden de compra (cantidad: stock_máximo - stock_actual)
            Sistema->>BaseDatos: Registra orden de compra pendiente
            BaseDatos-->>Sistema: Orden registrada
            Gerente->>Proveedor: Comunica necesidad (manual o automático)
        
        else Stock normal
            Sistema->>BaseDatos: Sin alertas nuevas
            Sistema->>Sistema: Continúa monitoreo
        end
    end
```

---

### Caso de Uso 05: Devolución de Medicamento Defectuoso

| Elemento | Descripción |
|----------|-------------|
| **Identificador** | UC-05 |
| **Nombre** | Devolución de Medicamento Defectuoso o Cambio |
| **Actor Principal** | Vendedor |
| **Actor Secundario** | Cliente, Sistema, Base de Datos |
| **Precondición** | El cliente presenta medicamento dentro de 7 días de compra, con recibo, en condición adecuada |
| **Descripción** | Un cliente devuelve un medicamento defectuoso, vencido o por cambio de presentación |
| **Postcondición** | La devolución se registra, el stock se incrementa, la comisión del vendedor se ajusta si aplica, y el cliente recibe reembolso o producto de cambio |

```mermaid
sequenceDiagram
    participant Cliente
    participant Vendedor
    participant Sistema
    participant BaseDatos

    Cliente->>Vendedor: Solicita devolución (presenta medicamento y recibo)
    Vendedor->>Sistema: Busca venta en historial
    Sistema->>BaseDatos: Consultar venta (número recibo)
    BaseDatos-->>Sistema: Venta encontrada con detalles

    alt Venta dentro de 7 días
        Sistema->>Sistema: Calcula: fechaActual - fechaVenta ≤ 7 días?
        
        alt Medicamento en condición valida
            Vendedor->>Cliente: ¿Motivo de devolución?
            Cliente->>Vendedor: Defectuoso / Vencido / Cambio presentación / Error
            Vendedor->>Sistema: Registra devolución con motivo
            Sistema->>BaseDatos: Reducir venta (estado: parcial o revertida)
            BaseDatos-->>Sistema: Venta actualizada
            Sistema->>BaseDatos: Incrementar stock del medicamento
            BaseDatos-->>Sistema: Stock actualizado
            
            alt Devolución por defecto/vencimiento
                Sistema->>BaseDatos: Incrementar cuenta de devoluciones por defecto
                Vendedor->>Cliente: Le ofrecemos reembolso completo o producto similar
                Cliente->>Vendedor: Prefiero reembolso
                Vendedor->>Sistema: Procesa reembolso
                Sistema->>BaseDatos: Crear transacción de reembolso
                BaseDatos-->>Sistema: Reembolso registrado
                Sistema-->>Vendedor: Reembolso $XX.XX procesado
                Vendedor->>Cliente: Reembolso realizado (efectivo/tarjeta)
            
            else Devolución por cambio
                Vendedor->>Sistema: Cliente solicita cambio por presentación diferente
                Sistema->>BaseDatos: Buscar medicamento alternativo disponible
                BaseDatos-->>Sistema: Medicamento alternativo encontrado
                Vendedor->>Cliente: Entrega nuevo medicamento
            end
            
            Sistema->>BaseDatos: Ajustar comisión del vendedor original (si aplica)
            BaseDatos-->>Sistema: Comisión ajustada
            Sistema->>BaseDatos: Registrar devolución en auditoría
            BaseDatos-->>Sistema: Auditoría registrada
            Sistema-->>Vendedor: Devolución completada
        
        else Medicamento dañado/abierto
            Sistema-->>Vendedor: "No se puede procesar - medicamento no válido"
            Vendedor->>Cliente: No podemos procesar esta devolución, el medicamento está dañado/abierto
        end
    
    else Fuera de período de devolución (>7 días)
        Sistema-->>Vendedor: "Fuera de período de devolución (máximo 7 días)"
        Vendedor->>Cliente: Lamentamos, pasaron más de 7 días desde la compra
    end
```

---

### Caso de Uso 06: Consulta de Historial de Compras del Cliente

| Elemento | Descripción |
|----------|-------------|
| **Identificador** | UC-06 |
| **Nombre** | Visualización de Historial de Compras del Cliente |
| **Actor Principal** | Vendedor/Cliente |
| **Actor Secundario** | Sistema, Base de Datos |
| **Precondición** | El cliente es miembro registrado del sistema o se proporciona su cédula/teléfono |
| **Descripción** | El vendedor busca un cliente y visualiza su historial completo de compras, medicamentos habituales y frecuencia |
| **Postcondición** | El vendedor puede ofrecer reabastecimiento o recordarle al cliente productos que suele comprar |

```mermaid
sequenceDiagram
    participant Vendedor
    participant Cliente
    participant Sistema
    participant BaseDatos

    Cliente->>Vendedor: Se acerca para comprar
    Vendedor->>Sistema: Busca cliente (por cédula, nombre o teléfono)
    Sistema->>BaseDatos: Consultar cliente
    BaseDatos-->>Sistema: Cliente encontrado o nuevo

    alt Cliente registrado
        Sistema-->>Vendedor: Datos del cliente + historial
        Vendedor->>Vendedor: Revisa compras previas
        Vendedor->>Cliente: ¿Trae los mismos medicamentos de siempre?
        Cliente->>Vendedor: Sí, más de lo mismo
        Vendedor->>Sistema: Busca productos frecuentes del cliente
        Sistema->>BaseDatos: Consultar medicamentos más comprados por cliente
        BaseDatos-->>Sistema: Top 5 medicamentos con frecuencia
        Sistema-->>Vendedor: Medicamentos habituales con stock actual
        Vendedor->>Cliente: Verifico que tiene en stock: Medicamento A, B, C
        Cliente->>Vendedor: Sí, llevo 2 de cada uno
        Vendedor->>Sistema: Registra compra (carga rápida de productos)
    
    else Cliente nuevo
        Sistema-->>Vendedor: Nuevo cliente - solicitar datos
        Vendedor->>Cliente: Primera vez aquí? Registremos tus datos
        Cliente->>Vendedor: Nombre, teléfono, dirección, cédula
        Vendedor->>Sistema: Ingresa nuevo cliente
        Sistema->>BaseDatos: Registra cliente nuevo
        BaseDatos-->>Sistema: Cliente creado con ID único
        Vendedor->>Cliente: Listo, próxima vez será más rápido
    end
```

---

## 8. Flujos de Trabajo Operacional

### 8.1 Flujo de Apertura de Farmacia (Inicio de Día)

1. El gerente abre la aplicación e inicia sesión.
2. El sistema genera automáticamente un resumen de alertas pendientes (stock bajo, vencimientos, etc.).
3. Se verifican devoluciones de mercadería en tránsito.
4. Se revisan pedidos especiales de clientes.
5. Se activa el módulo de ventas para los vendedores.

### 8.2 Flujo de Cierre de Farmacia (Fin de Día)

1. El sistema detiene el módulo de ventas a la hora de cierre.
2. Se genera automáticamente un resumen de ventas del día.
3. Se totaliza monto en caja y se reconcilia con el sistema.
4. Se genera reporte de vendedores con comisiones del día.
5. Se realiza respaldo automático de datos.
6. Se cierran todas las sesiones de vendedores.

---

## 9. Arquitectura Técnica General

```
┌─────────────────────────────────────────────────────────┐
│           Aplicación Web (Navegador)                    │
│  - Interfaz de Vendedor (Venta rápida)                  │
│  - Panel de Gerente (Reportes y alertas)                │
│  - Módulo de Farmacéutico (Validación recetas)          │
└────────────┬────────────────────────────────────────────┘
             │ HTTPS
┌────────────▼────────────────────────────────────────────┐
│        Backend - Servidor de Aplicación                 │
│  - API REST con autenticación                           │
│  - Validación de lógica de negocio                       │
│  - Procesamiento de transacciones                        │
│  - Generación de reportes                               │
└────────────┬────────────────────────────────────────────┘
             │
┌────────────▼──────────────────────────────────────┐
│     Base de Datos Relacional (PostgreSQL)         │
│  - Tablas de medicamentos, ventas, recetas        │
│  - Logs de auditoría                              │
│  - Reportes e historial                           │
└───────────────────────────────────────────────────┘
```

---

## 10. Consideraciones de Seguridad

- **Autenticación Multi-factor**: Gerentes y Farmacéuticos usan dos factores de autenticación.
- **Encriptación**: Datos de recetas y medicamentos controlados encriptados en base de datos.
- **Control de Acceso**: Roles basados en permisos (Vendedor, Farmacéutico, Gerente, Admin).
- **Auditoría Completa**: Toda operación con medicamentos controlados registra usuario, hora y dirección IP.
- **Backup Automático**: Copias de seguridad diarias encriptadas.

---

## 11. Conclusión

El Sistema de Gestión Integral de Farmacia representa una solución tecnológica completa que transforma la operación de una farmacia moderna. Al automatizar procesos críticos, asegurar cumplimiento normativo y proporcionar información en tiempo real, permite que los administradores se enfoquen en estrategia comercial mientras que los vendedores ofrecen mejor atención al cliente con información precisay actualizada.
