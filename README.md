# Accidentabilidad laboral en Chile: base de datos SQL y análisis exploratorio (2014–2025)

Base de datos relacional y análisis exploratorio de los accidentes del trabajo, de trayecto y enfermedades profesionales cubiertos por el seguro de la Ley N° 16.744, construida a partir de los anuarios estadísticos de la Superintendencia de Seguridad Social (SUSESO).

## Problema

Las estadísticas oficiales de accidentabilidad laboral se publican como anuarios en Excel: un archivo por año, con decenas de cuadros cruzados cuya numeración cambia entre ediciones. Este formato dificulta analizar tendencias de largo plazo y comparar sectores económicos, regiones u organismos administradores.

Este proyecto transforma doce anuarios (2014–2025) en una base de datos limpia, validada y consultable con SQL, y la utiliza para identificar dónde se concentran la frecuencia y la gravedad de los accidentes laborales.

## Preguntas de análisis

1. ¿Cómo evolucionó la tasa de accidentabilidad entre 2014 y 2025, a nivel nacional y por mutualidad, y qué efecto tuvo la pandemia de 2020?
2. ¿Qué sectores tienen la mayor tasa de accidentes y cuáles concentran el mayor volumen?
3. ¿Dónde son más graves los accidentes, medidos por días perdidos por accidente y tasa de mortalidad?
4. ¿Qué brechas existen por sexo en accidentes del trabajo, de trayecto y enfermedades profesionales?
5. ¿Cómo varía la accidentabilidad entre regiones, normalizada por trabajadores protegidos?
6. ¿Cómo se compara la ACHS con MUSEG e IST, sector por sector?
7. ¿Influye el tamaño de la empresa en la frecuencia y la gravedad de los accidentes?

## Datos

| Atributo | Detalle |
|---|---|
| Fuente | Superintendencia de Seguridad Social (SUSESO) |
| Publicación | Estadísticas de la Seguridad Social, ediciones 2014 a 2025 |
| Formato | Un archivo `.xlsx` por año |
| Cobertura | Capítulo I: Régimen de Accidentes del Trabajo y Enfermedades Profesionales |
| Desagregaciones | Actividad económica, región, sexo, tamaño de empresa y organismo administrador (ACHS, MUSEG, IST, ISL) |

Los archivos originales no se incluyen en el repositorio; se descargan con `src/descarga.py`.

Consideraciones:

- Las tasas oficiales de accidentabilidad excluyen al ISL debido a la subnotificación de sus denuncias.
- La clasificación de actividad económica puede cambiar entre ediciones; la armonización aplicada se documenta en el notebook de extracción.

## Metodología

1. **Extracción**: cada cuadro se localiza por su título (no por su número), se lee su bloque de datos y se convierte a formato largo (tidy).
2. **Validación**: se verifican nulos, tipos y duplicados, y se comparan los totales calculados con las filas de total publicadas en cada cuadro.
3. **Base de datos**: los datos se cargan en SQLite con tablas de dimensiones (año, actividad económica, región, organismo administrador, sexo, tamaño de empresa) y tablas de hechos por nivel de desagregación.
4. **Consultas SQL**: CTE, JOIN, agregaciones, funciones de ventana (`LAG`, `RANK`) y vistas reutilizables. Una consulta por pregunta de análisis.
5. **Análisis exploratorio**: visualizaciones en Seaborn con un estilo gráfico unificado.

Indicadores principales:

- Tasa de accidentabilidad: $T = \dfrac{\text{accidentes}}{\text{trabajadores protegidos}} \times 100$
- Días perdidos promedio por accidente: $\bar{d} = \dfrac{\text{días perdidos}}{\text{accidentes}}$
- Tasa de mortalidad: $M = \dfrac{\text{fallecidos}}{\text{trabajadores protegidos}} \times 10^{5}$

## Estructura del repositorio

```text
accidentabilidad-laboral-chile-eda-sql/
├── data/
│   ├── raw/            # anuarios .xlsx descargados (no se versionan)
│   └── processed/      # tablas en formato largo (.csv)
├── db/                 # base SQLite (regenerable, no se versiona)
├── sql/
│   ├── schema.sql      # definición de tablas
│   ├── vistas.sql      # vistas de tasas e indicadores
│   └── consultas/      # una consulta por pregunta de análisis
├── src/
│   ├── descarga.py     # descarga de anuarios
│   ├── extraccion.py   # lectura de cuadros por título y paso a formato largo
│   ├── carga_db.py     # creación y carga de la base SQLite
│   └── graficos.py     # estilo Seaborn y funciones de gráficos
├── notebooks/
│   ├── 01_extraccion_y_validacion.ipynb
│   ├── 02_base_de_datos_y_consultas_sql.ipynb
│   └── 03_analisis_exploratorio.ipynb
├── figuras/
├── resultados/
├── plan.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Cómo reproducir

Requisitos: Python 3.11 y Git.

```bash
git clone https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql.git
cd accidentabilidad-laboral-chile-eda-sql
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Luego ejecutar los notebooks en orden:

1. `notebooks/01_extraccion_y_validacion.ipynb`
2. `notebooks/02_base_de_datos_y_consultas_sql.ipynb`
3. `notebooks/03_analisis_exploratorio.ipynb`

En Linux o macOS, el entorno se activa con `source .venv/bin/activate`.

## Resultados clave

Sección en desarrollo. Se completará con las cifras y figuras obtenidas en el análisis.

## Tecnologías

- Python 3.11
- pandas y openpyxl
- SQLite y SQL
- Seaborn y Matplotlib
- Jupyter

## Autor

Jorge Álvarez Ossandón · [github.com/jaossandon](https://github.com/jaossandon)