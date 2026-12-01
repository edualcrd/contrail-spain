# Contrail Spain — Tráfico Aéreo en Vivo y Huella de Carbono

Pipeline de Big Data para la monitorización en tiempo real del espacio aéreo español y la estimación de emisiones de CO2 mediante el cruce de telemetría aérea en vivo con catálogos históricos de aeronaves y factores de emisión europeos.

---

## Características Principales (Features)
- **Ingesta en tiempo real (Streaming):** Captura periódica de posición, altitud, velocidad y rumbo de aeronaves sobre España.
- **Ingesta histórica (Batch):** Obtención automatizada de metadatos de aeronaves (`icao24` a modelo/aerolínea) e indicadores ambientales oficiales.
- **Cruce y enriquecimiento:** Asociación de vuelos activos con su modelo de aeronave y cálculo estimado de huella de carbono.
- **Despliegue reproducible:** Infraestructura basada en contenedores Docker.

---

## Tecnologías Utilizadas
- **Lenguaje:** Python 3.11+
- **Ingesta y Procesado:** Requests / HTTPX, Pandas *(próximamente: Apache Kafka, Apache Spark)*
- **Almacenamiento:** *(próximamente: MongoDB / PostgreSQL / MinIO)*
- **Infraestructura:** Docker & Docker Compose
- **Visualización:** *(próximamente: Grafana / Streamlit)*

---

## Requisitos Previos
- [Git](https://git-scm.com/)
- [Python 3.11+](https://www.python.org/) (o [uv](https://docs.astral.sh/uv/) para gestión de entornos)
- [Docker](https://www.docker.com/) y Docker Compose
- Cuenta gratuita en [OpenSky Network](https://opensky-network.org/) (para evitar límites estrictos de la API)

---

## Instalación y Configuración

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/TU_USUARIO/aerotrack-bigdata.git](https://github.com/TU_USUARIO/aerotrack-bigdata.git)
   cd aerotrack-bigdata
