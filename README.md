# ParkUPS — Servicios Distribuidos con Contenedores (Entregable 3)

Implementación contenerizada y orquestada con **Docker Compose** del sistema distribuido de gestión de parqueaderos **ParkUPS**, integrando comunicación entre procesos mediante sockets **TCP** y **UDP** junto con persistencia histórica en **PostgreSQL**.

## Estructura del Proyecto

```text
ParkUPS/
├── .dockerignore
├── .env.example
├── compose.yaml
├── README.md
├── db/
│   └── init.sql             # Script de inicialización de PostgreSQL
├── comun/
│   ├── __init__.py
│   └── protocolo.py         # Framing TCP (prefijo 4 bytes) y datagramas UDP
├── central/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── servidor.py          # Servidor Central TCP/UDP conectado a PostgreSQL
├── garita/
│   ├── Dockerfile
│   └── simulador_garita.py  # Nodo Garita escalable (TCP eventos + UDP latidos)
├── panel/
│   ├── Dockerfile
│   └── panel_ocupacion.py   # Panel informativo en tiempo real por UDP
└── admin/
    ├── Dockerfile
    └── cliente_admin.py     # Cliente administrativo TCP (ejecución bajo demanda)