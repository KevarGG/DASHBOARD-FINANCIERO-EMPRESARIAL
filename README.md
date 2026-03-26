# 📊 Dashboard Financiero Empresarial – Power BI

Dashboard interactivo de gestión financiera empresarial desarrollado en Power BI con dos páginas analíticas: **Análisis de Gastos Corporativos** y **Análisis de Facturación**.

---

## 📌 Descripción

### Página 1 – Análisis de Gastos Corporativos
Consolidación y análisis de **1,170 registros** de gastos de 4 departamentos (Administración, RRHH, Contabilidad y Comercial).

**KPIs principales:**
- Total Gastos
- Gastos Pagados
- Gastos Pendientes
- % Gastos Pagados

**Visualizaciones:**
- Gráfico de dona: Gastos Pagados vs Pendientes
- Gráfico de barras: Total Gastos por Departamento
- Treemap: Total Gastos por Concepto
- Gráfico de líneas: Evolución mensual de gastos
- Segmentador por Departamento y Año

---

### Página 2 – Análisis de Facturación
Análisis de **1,981 facturas** con modelo de datos relacional de 4 tablas.

**KPIs principales:**
- Total Facturado
- Facturas Pagadas
- Facturas Pendientes
- Número de Facturas
- % Facturas Pagadas

**Visualizaciones:**
- Gráfico de dona: Facturado Pagado vs Pendiente
- Gráfico de barras: Total Facturado por Cliente
- Gráfico de barras: Total Facturado por Concepto
- Gráfico de líneas: Evolución mensual de facturación
- Segmentador por Sector y Año

---

## 🛠️ Técnicas aplicadas

| Técnica | Descripción |
|--------|-------------|
| **Power Query** | Consolidación de 4 hojas mediante Anexar Consultas |
| **Modelo estrella** | 4 tablas relacionadas: T_FACTURAS, T_CLIENTES, T_CONCEPTOS, T_SECTORES |
| **Medidas DAX** | SUM, CALCULATE, DIVIDE, COUNTROWS |
| **Filtros interactivos** | Segmentadores por departamento, sector y año |
| **Power BI Services** | Dashboard publicado en la nube |

---

## 🗄️ Modelo de datos
```
T_FACTURAS ──── T_CLIENTES
     │               │
     │           T_SECTORES
     │
T_CONCEPTOS
```

---

## 📊 Datasets

| Dataset | Registros |
|---------|-----------|
| Gastos corporativos | 1,170 |
| Facturas | 1,981 |
| Clientes | 15 |
| Conceptos | 10 |
| Sectores | 6 |

---

## 🚀 Cómo usar

1. Descarga el archivo `.pbix`
2. Abre con **Power BI Desktop**
3. Actualiza la ruta de los archivos Excel en **Power Query → Configuración de origen de datos**
4. Haz clic en **Actualizar** para cargar los datos

---

## 🧑‍💻 Autor

**Kevin Alfonso Arrieta Ricardo**
Estudiante de Ingeniería de Sistemas – Universidad de la Costa (CUC)
📧 kevar4@gmail.com
🔗 [GitHub](https://github.com/KevarGG)
