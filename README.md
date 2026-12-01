# **Estrategia comercial de Andes Capital Real Estate**

Como analista de datos en Andes Capital Real Estate una empresa inmobiliaria que necesita comprender mejor el desempeño comercial, la cual gestiona la venta de diferentes **tipos de propiedades** a través de distintos canales de venta y segmentos de clientes.

El sector inmobiliario necesita evaluar su **desempeño comercial** para comprender su crecimiento, rentabilidad y comportamiento de clientes.


## **Análisis Comercial Inmobiliario**
<img width="48" height="48" alt="powerbi" title="Power BI" src="https://github.com/user-attachments/assets/74d90ceb-dba4-44ab-a5b4-4d687216252b" /> <img width="48" height="48" alt="tableau" title="Tableau" src="https://github.com/user-attachments/assets/81adb73b-2739-4d1c-a0c9-e6eaadcf45de" />


## **Objetivo**
Construir un **dashboard ejecutivo** que permita analizar ventas, clientes y propiedades para apoyar decisiones estratégicas basadas en datos.

## **📂 Descripción de los Datasets**

🔹 **hecho_ventas_propiedades**  
Tabla de hechos con las transacciones de venta (precio, cliente, propiedad, canal, fecha).

🔹 **dim_clientes**  
Información y segmentación de clientes.

🔹 **dim_propiedades**  
Características de las propiedades (tipo, tamaño, ubicación, etc).

🔹 **dim_fecha**  
Tabla calendario que deberá ser creada como parte del modelado.


## **🔄 Flujo general del proyecto**

| Paso | Acción | Resultado |
| ---- | ----- | ------ |
| 1. Limpieza de datos |	Validar tipos de datos, nulos y duplicados. |	Dataset listo para análisis. |
| 2. Crear tabla calendario | Construir dim_fecha para análisis temporal. | Base para inteligencia de tiempo. |
| 3. Modelado de datos | Construir esquema estrella. |	Modelo analítico correcto. |
| 4. Crear medidas |	Construir métricas comerciales e inteligencia de tiempo. |	Insights del negocio. |
| 5. Diseñar dashboard |	Crear páginas de análisis ejecutivo, comercial y cohortes. |	Visualización clara. |
| 6. Resumen ejecutivo |	Interpretar resultados y generar recomendaciones. |	Insights estratégicos. |


## **🧹 1. Limpieza de datos**

Antes del modelado, debes validar y depurar la información.

#### **Tipos de datos**

- `fecha_venta` debe estar en formato **Date**.
  
  *Observación* Los datos ya se encontraban en el formato correcto.
- Los campos numéricos deben estar correctamente formateados.

  *Observación* Los datos se encontraban en el formato correcto.
- `porcentaje_comision` debe estar en formato **porcentaje**.

  *Observación* El campo no se encontraba en formato correcto, se realiza la transformación para que quede como se solicita

#### **Valores nulos**

- Revisar valores **nulos** en las tablas.

  *Observaciones* No hay datos nulos.

#### **Duplicados**

- Validar que no existan duplicados en las claves primarias de:
  - `dim_clientes`
  - `dim_propiedades`

    *Observación* No se encontraron duplicados.


## 📅 2. Creación de tabla calendario

Se crea una tabla calendario llamada **dim_fecha**.

```sql
Dim_Fecha = 
ADDCOLUMNS(
    CALENDAR( MIN(hecho_ventas_propiedades[fecha_venta]), MAX(hecho_ventas_propiedades[fecha_venta]) ),
    "Año", YEAR([Date]),
    "Mes", FORMAT([Date], "MMMM"),
    "Mes Numero", MONTH([Date]),
    "Año-Mes", FORMAT([Date], "YYYY-MM"))
````

- Como se observa, se utilizan las funciones `CALENDAR` y `ADDCOLUMNS`.
- El rango de fechas se construye dinámicamente desde la **fecha mínima** hasta la **fecha máxima** de ventas en `hecho_ventas_propiedades`. Mín.	02/01/2023    Máx.	31/12/2024
- Incluye las siguientes columnas:
  - Año
  - Mes (nombre)
  - Número de mes
  - Año-Mes (formato `YYYY-MM`)


## **🧩 3. Modelado de datos**

#### Modelo realizado: Esquema estrella

El modelo se estructura en formato estrella:

- `hecho_ventas_propiedades` como tabla central.
- Tablas dimensionales conectadas:
  - `dim_clientes`
  - `dim_propiedades`
  - `dim_fecha` (creada por ti, en caso de que aplique)

Las relaciones que se encuentran en este modelo son:

- Cardinalidad **uno a muchos (1:*)**
- Dirección de filtro **simple (single)**
- Relaciones basadas en las claves correctas
- Todas las relaciones deben estar **activas**

<img width="625" height="481" alt="image" src="https://github.com/user-attachments/assets/a40875d8-114f-4a65-8dea-c0bd14498ca2" />


## **📊 Paso 4: Creación de medidas**

#### **🔹 Medidas base**

- **Ingreso Total** (suma del `precio_venta`)
```sql
$ Ingreso Total = SUM(hecho_ventas_propiedades[precio_venta])
```
- **Cantidad de Ventas** (distinctcount de `id_venta`)
```sql
Cantidad de Ventas = DISTINCTCOUNT(hecho_ventas_propiedades[id_venta])
```
- **Ticket Promedio** (primedio de `precio_venta`)
```sql
$ Ticket Promedio = AVERAGE(hecho_ventas_propiedades[precio_venta])
```
- **Comisión Total** (suma de `monto_comisión`)
```sql
$ Comision Total = SUM(hecho_ventas_propiedades[monto_comision])
```
<br>

#### **🔹 Medidas con contexto de filtro**

Se utilizan **medidas de participación (%)**,  las cuales permiten que se modifique el contexto de filtro.

- **Participación de ingresos por tipo de propiedad**
```sql
% Tipo de Propiedad = DIVIDE([$ Ingreso Total], CALCULATE([$ Ingreso Total], ALL(dim_propiedades[tipo_propiedad])))
```
- **Participación de ingresos por canal de venta**
```sql
% Canal de Venta = DIVIDE([$ Ingreso Total], CALCULATE([$ Ingreso Total], ALL(hecho_ventas_propiedades[canal_venta])))
```
- **Participación de ingresos por segmento de cliente**
```sql
% Segmento Cliente = DIVIDE([$ Ingreso Total], CALCULATE([$ Ingreso Total], ALL(dim_clientes[segmento_comprador])))
```

Estas medidas se utilizan principalmente en los **tooltip o etiqueta adicionales en los gráficos** del dashboard para complementar el análisis.
<br>
<br>

#### **🔹 Inteligencia de tiempo**

Utilizando la tabla **`dim_fecha`** se crean las siguientes medidas:

- **Ventas del año anterior**
```sql
$ Ingreso Año Anterior = CALCULATE( [$ Ingreso Total], SAMEPERIODLASTYEAR(Dim_Fecha[Date]) )
```
- **Crecimiento Year over Year (YoY)**
```sql
YoY % = DIVIDE( [$ Ingreso Total] - [$ Ingreso Año Anterior], [$ Ingreso Año Anterior])
```

Estas métricas permiten analizar la evolución del negocio en el tiempo.
<br>
<br>

#### **🔹 Medidas para análisis de cohortes**

Se crean cálculos que permitan analizar **si los clientes vuelven a comprar después de su primera compra**.

⚠️ Estos cálculos se crean como **columnas calculadas**, no como medidas.
Todas deben crearse en la tabla **`hecho_ventas_propiedades`**.

- **Primera compra por cliente** → fecha mínima de compra de cada cliente.
```sql
# Primera Compra = CALCULATE(MIN(hecho_ventas_propiedades[fecha_venta]), ALLEXCEPT(hecho_ventas_propiedades, hecho_ventas_propiedades[id_cliente]))
```
- **Mes Cohorte** → mes en que el cliente realizó su **primera compra** (mes de adquisición).
```sql
# cohorte = FORMAT(hecho_ventas_propiedades[# Primera Compra], "YYYY-MM")

# Meses desde inicio = DATEDIFF([# Primera Compra], hecho_ventas_propiedades[fecha_venta], MONTH)
```
- **Mes Venta** → mes en que ocurre cada transacción. Este campo permite identificar **cuándo el cliente vuelve a comprar** después de su primera compra.
```sql
# Mes Venta = FORMAT(hecho_ventas_propiedades[fecha_venta], "YYYY-MM")
```

Estos cálculos permiten construir una **matriz de cohortes** donde:

- **Filas** representen el **mes de cohorte**
- **Columnas** representen el **mes de venta**
- **Valores** muestren **cantidad de ventas e ingresos**

## **📊 5. Estructura del reporte**

El dashboard contiene las siguientes páginas.
<br>
<br>

#### **1️⃣ Overview Ejecutivo**

Muestra **el desempeño general del negocio**.

- **KPIs principales**
  - Ingreso Total
  - Cantidad de Ventas
  - Ticket Promedio
  - Comisión Total
- **Tendencia de ventas en el tiempo**
- **Ingresos o ventas por ciudad**
- **Crecimiento Year over Year (YoY)**


<img width="1253" height="707" alt="image" src="https://github.com/user-attachments/assets/e8b6477a-de24-41ec-8a36-43be4c8ad6e1" />
<br>
&nbsp;
<br>
<img width="1250" height="702" alt="08_01_andescapital_overview" src="https://github.com/user-attachments/assets/4f6ede85-fbd8-41d0-98f6-0400db8050bc" />

<br>


#### **2️⃣ Análisis Comercial**

Permite analizar **qué productos, canales y clientes generan más ingresos**.

- **Ventas o ingresos por canal de venta**
- **Ventas o ingresos por segmento de cliente**
- **Tabla con formato condicional (colores semáforo)**
- Campos que se consideran:
  - tipo_propiedad
  - Ingreso Total
  - Cantidad Ventas
  - Ticket Promedio

<br>

<img width="1250" height="702" alt="image" src="https://github.com/user-attachments/assets/6a81d702-1bb8-4218-923c-ac416b4fa444" />
<br>
&nbsp;
<br>
<img width="1247" height="702" alt="08_02_andesaapital_analisiscomercial" src="https://github.com/user-attachments/assets/0c23d78a-b4f4-43e5-bf33-87f2e347c688" />

Se usa **tooltips con medidas de participación (%)**.

<br>

#### **3️⃣ Análisis de Cohortes**

Permite analizar **recurrencia de clientes**.

- **Matriz de cohortes**
  - Filas → Mes Cohorte
  - Columnas → Mes Venta
  - Valores → Cantidad Ventas o Ingreso Total
- **Matriz de cohorte de ingresos**

Esto permite observar **si los clientes vuelven a comprar y comparar cohortes en el tiempo**.

<br>

<img width="1253" height="705" alt="image" src="https://github.com/user-attachments/assets/d8700f9e-0878-4c58-9c43-211afbb9d73b" />
<br>
&nbsp;
<br>
<img width="1247" height="702" alt="08_03_andescapital_cohorte" src="https://github.com/user-attachments/assets/be3ee502-966d-4ad7-8c59-bf9d8a612350" />

<br>

## **📝 6. Resumen Ejecutivo**

**Hallazgos clave**
- El ingreso total del periodo **2024** fue de **$ 3.16 mil Millones** generado por un total de **4.46 mil** ventas.
- El tipo de propiedad que genera mayor revenue es **la Casa**.
- La ciudad con mayor volumen de ventas es **Bogotá**.
- El canal de venta más eficiente en términos de ingresos es **Corredor**.
- El ingreso más alto se concentra en el mes de la compra inicial; aunque el cliente regrese, el ingreso generado por la cohorte o recurrencia no vuelve a alcanzar el nivel de la compra inicial.

**Métricas principales**
- Ingreso Total: **$ 3.16 mil Millones**
- Cantidad de Ventas: **4.46 mil**
- Ticket Promedio:  **$ 710.39 mil**
- Comisión Total:  **$ 105.89 mil**

**Insights accionables**
- El segmento de clientes ***Primera Vez*** concentra la mayor parte del ingreso.
- Los clientes adquiridos en las cohortes de **maduras (meses 10 a 15)** muestran mayor recurrencia.
- Las ventas muestran un crecimiento de ***11.14%*** YoY.

**Recomendaciones estratégicas**
- Priorizar la comercialización de propiedades tipo **Casa**.
- Fortalecer el canal de ventas **Corredor** que presenta mayor participación en el revenue.
- Implementar estrategias de retención para mejorar la recompra en cohortes recientes, considerando que el ticket promedio tiende a disminuir con el tiempo.


Se adjuntan archivos en caso de que se desee replicar el escenario en su equipo de cómputo con Power BI:
 - dim_clientes.csv
 - dim_propiedades.csv
 - hecho_ventas_propiedades.csv
 - Andes_Capital_dashboard.pbix
