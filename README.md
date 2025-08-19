# Telecom X — Análisis de Evasión de Clientes (Churn)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<TU_USUARIO>/<TU_REPO>/blob/main/TelecomX_LATAM.ipynb)

Proyecto de análisis exploratorio y preparación de datos para comprender los factores asociados a la **evasión de clientes (churn)** en una telco ficticia: **Telecom X**.  
El notebook guía el flujo completo: **Extracción → Transformación (ETL) → EDA → Informe** y un **extra opcional de correlaciones**.

---

## 📌 Objetivos

- Importar y manipular datos desde **API** o **Google Drive**.
- Aplicar **ETL** para limpiar, tipificar y derivar variables útiles (p.ej. `Cuentas_Diarias`).
- Realizar un **EDA** con visualizaciones para entender patrones de churn.
- Entregar un **informe ejecutivo** dentro del mismo notebook con insights y recomendaciones.
- (Opcional) Explorar **correlaciones** para informar futuros modelos predictivos.

---

## 🧱 Estructura del repositorio

```
.
├─ TelecomX_LATAM.ipynb        # Notebook principal (Colab-first)
├─ TelecomX_diccionario.md     # Diccionario de datos (descripción de campos)
├─ README.md                   # Este archivo
├─ data/                       # (opcional) Datasets locales (no versionar)
└─ docs/                       # (opcional) Material adicional / capturas
```

> Recomendado: añadir `data/` a `.gitignore` si vas a manejar archivos locales grandes.

---

## 🚀 Ejecución (Google Colab recomendado)

1. Abre el notebook con el botón **Open in Colab** o súbelo a tu Drive.
2. Ejecuta la celda **Extracción**:
   - Intentará leer desde una **API** (si configuraste credenciales).
   - Si no hay API, leerá desde **Google Drive** el archivo `TelecomX_Data.json`.
3. Ejecuta la celda **Transformación** para aplanar, tipificar y crear variables derivadas.
4. Ejecuta la celda **EDA** para estadísticas, gráficos y análisis por segmentos.
5. Ejecuta la celda **Informe** para generar el reporte ejecutivo dentro del notebook.
6. (Opcional) Ejecuta la celda **Extra (Correlaciones)** para análisis adicional.

---

## 🔐 Configuración de API (opcional)

Si tu fuente es una API, crea un archivo en tu Google Drive llamado `telecomx_api_config.json` con este contenido:

```json
{
  "API_BASE_URL": "https://api.telecom-x.example",
  "API_TOKEN": "TU_TOKEN",
  "API_ENDPOINT": "/v1/customers"
}
```

El notebook detectará automáticamente este archivo y lo usará en la celda **Extracción**.  
Si no existe, hará **fallback** a `TelecomX_Data.json` en tu Drive.

---

## 🧹 Transformación y Features

- Aplanado de estructuras anidadas (`customer`, `phone`, `internet`, `account`).
- Normalización de nombres a `snake_case`.
- Tipificación de numéricas y categóricas.
- Target binario: `churn_flag` (1=evadido, 0=retenido) a partir de `churn` (Yes/No).
- Conversión de respuestas **Sí/No** a bins `*_bin` (1/0) sin sobreescribir las originales.
- **`Cuentas_Diarias`**: derivada de `charges_monthly / 30.4375` (promedio astronómico de días/mes).
- Reconstrucción de `charges_monthly` con `charges_total/tenure` cuando sea posible.

---

## 📊 EDA y Visualizaciones

- **Estadísticas descriptivas**: media, mediana, desviación estándar, IQR, % nulos, % ceros.
- **Distribución de churn**: tasa global y gráfico de proporciones.
- **Churn por variables categóricas**: `gender`, `contract`, `payment_method`, `internet_service`, etc., mostrando **lift** vs tasa global.
- **Numéricas por churn**: `tenure`, `charges_total`, `charges_monthly`, `Cuentas_Diarias` con boxplots e histogramas/KDE.

---

## 🧾 Informe Ejecutivo (dentro del notebook)

Genera un **Markdown** con:

1. **Introducción** (problema de churn).
2. **Limpieza y tratamiento** (qué se hizo y por qué).
3. **EDA** (resumen con gráficos soporte).
4. **Conclusiones e insights** (segmentos de riesgo, gradientes).
5. **Recomendaciones** (acciones de retención, onboarding, métodos de pago, etc.).
6. **Próximos pasos de Data Science** (features, split temporal, modelos base, métricas).

Se actualiza automáticamente al re-ejecutar la celda del informe.

---

## ➕ Extra (Opcional): Correlaciones

- Construye `services_count` (cantidad de servicios y add-ons por cliente).
- Calcula correlaciones de Pearson (incluida la relación entre `Cuentas_Diarias` y `churn_flag`).
- Visualiza **heatmap** de correlaciones y curvas de churn por cantidad de servicios.

---

## 🧪 Reproducibilidad (local opcional)

Aunque el flujo está optimizado para Colab, si querés correrlo localmente:

```bash
python -m venv .venv
source .venv/bin/activate        # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt  # opcional, ver bloque abajo
```

**Requisitos sugeridos**:
```
pandas==2.2.2
numpy==1.26.4
matplotlib==3.8.4
seaborn==0.13.2
scikit-learn==1.4.2
pyarrow==16.1.0
requests>=2.31.0
```

> Nota: El notebook asume Google Drive para lectura de datos y config; adapta rutas si trabajás 100% local.

---

## 🧩 Diccionario de datos (extracto)

- `customer_id`: identificador único.
- `churn` / `churn_flag`: baja del cliente (Yes/No) / (1/0).
- `gender`, `senior_citizen`, `partner`, `dependents`.
- `tenure`: meses de contrato.
- `phone_*`: telefonía (servicio y múltiples líneas).
- `internet_*`: internet y add-ons (seguridad, backup, soporte, streaming).
- `contract`, `paperless_billing`, `payment_method`.
- `charges_monthly`, `charges_total`.
- `Cuentas_Diarias`: gasto diario aproximado.

> Ver `TelecomX_diccionario.md` para la descripción completa.

---

## 🧰 Troubleshooting

- **“No existe df_ready ni df. Ejecuta la celda de Extracción.”**  
  Re-ejecutá la celda **Extracción** (monta Drive/lee API) y luego **Transformación**.

- **“No se encontró TelecomX_Data.json en tu Drive.”**  
  Subí el archivo a cualquier carpeta de tu Google Drive; el notebook lo busca por nombre.

- **API no disponible / credenciales faltantes**  
  Asegurate de tener `telecomx_api_config.json` en tu Drive o configurar variables de entorno en Colab.

---

## 🤝 Contribuir

1. Crea un branch: `feature/mi-mejora`.
2. Asegura reproducibilidad en Colab.
3. Envía PR con descripción clara y, si aplica, capturas de gráficos.

---

## 📄 Licencia

Este proyecto se distribuye bajo licencia **MIT**. Ajusta la licencia según tus necesidades.

---

## ✍️ Autoría

- **Equipo DS** – Telecom X (proyecto educativo).  
- Mantenido con enfoque **Colab-first** y buenas prácticas de **ETL + EDA** para problemas de churn.
