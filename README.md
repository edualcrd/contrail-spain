# Contrail Spain — Tráfico Aéreo en Vivo y Huella de Carbono

Pipeline de Big Data para la monitorización en tiempo real del espacio aéreo español y la estimación de emisiones de CO2 mediante el cruce de telemetría aérea en vivo con catálogos oficiales de aeronaves e indicadores ambientales europeos.

---

## Fuentes de Datos (Ingesta)

| Fuente | Tipo | Frecuencia | Enlace |
| :--- | :--- | :--- | :--- |
| **OpenSky Network API** | Streaming (*Near Real-Time*) | Alta (cada 5–10 s) | [opensky-network.org](https://opensky-network.org/) · [Docs API REST](https://openskynetwork.github.io/opensky-api/rest.html) |
| **OpenSky Aircraft Database** | Batch (CSV) | Baja (mensual) | [OpenSky Datasets (Metadata)](https://opensky-network.org/datasets/metadata/) |
| **Eurostat / EEA** | Batch (API / CSV) | Baja (trimestral/anual) | [Eurostat Transport](https://ec.europa.eu/eurostat/web/transport/database) · [EEA](https://www.eea.europa.eu/) |

---

## Características Principales (Features)
- **Ingesta en tiempo real (Streaming):** Captura periódica de posición, altitud, velocidad y rumbo de aeronaves que sobrevuelan España.
- **Ingesta histórica y de referencia (Batch):** Descarga automatizada del catálogo de aeronaves (`icao24` a modelo/aerolínea) y factores de emisión europeos.
- **Enriquecimiento de datos:** Cruce entre vuelos activos y su modelo de aeronave para estimar la huella de carbono en directo.
- **Despliegue reproducible:** Infraestructura modular basada en contenedores Docker.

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
- [Python 3.11+](https://www.python.org/) (recomendado gestionar con [uv](https://docs.astral.sh/uv/) o `venv`)
- [Docker](https://www.docker.com/) y Docker Compose
- Cuenta gratuita en [OpenSky Network](https://opensky-network.org/) para ampliar la cuota diaria de peticiones a la API.

---

## Instalación y Configuración

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/edualcrd/contrail-spain.git](https://github.com/edualcrd/contrail-spain.git)
   cd contrail-spain
