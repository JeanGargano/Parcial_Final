# Resumen del Parcial – Servicios Telemáticos en la Nube
    En este parcial se desarrolló el proceso completo de despliegue, aseguramiento y    monitoreo de una aplicación web siguiendo prácticas DevOps modernas. El trabajo incluyó:

# 1. Contenerización y despliegue local con Docker
    Se clonó la MiniWebApp y se configuró un servidor web (Apache/Nginx) con HTTPS y redirección automática desde HTTP. Se creó un Dockerfile y un docker-compose.yml para ejecutar la aplicación de forma orquestada y segura en un entorno local.

# 2. Despliegue en AWS EC2
    Se levantó una instancia EC2, se configuraron reglas de seguridad para tráfico HTTP/HTTPS y se instaló Docker. La aplicación se desplegó mediante Docker Compose y se comprobó su acceso remoto mediante la IP pública.

# 3. Monitoreo con Prometheus y Node Exporter
    Se instaló Prometheus y se configuró el archivo prometheus.yml para recolectar métricas del sistema y del Node Exporter (CPU, memoria, disco). Además, se documentaron tres métricas clave y se configuraron alertas básicas, como uso de CPU superior al 80%.

# 4. Visualización con Grafana
    Se instaló Grafana y se integró con Prometheus como fuente de datos. Se creó un dashboard con paneles de CPU, memoria y un gauge de espacio en disco. También se importó un dashboard desde la librería oficial de Grafana.

# Tecnologías

- **Python 3.9** - Lenguaje de programación
- **Flask 3.1.0** - Framework web
- **SQLAlchemy** - ORM para manejo de base de datos
- **Gunicorn 23.0.0** - Servidor WSGI para producción
- **MySQL 8.0** - Sistema de gestión de base de datos
- **Nginx** - Reverse proxy y servidor web
- **Docker** - Plataforma de contenedores
- **Docker Compose** - Orquestación de contenedores
- **AWS EC2** - Servidor en la nube

# Ejecución Local

```bash
# Clonar repositorio
git clone https://github.com/tu-usuario/MINIWEBAPP.git
cd MINIWEBAPP
# Inicial Maquina virtual con vagrant
vagrant up
# Iniciar servicios
docker-compose up -d

```

# Estructura del Proyecto
MINIWEBAPP/
├── docker-compose.yml           # Orquestación de servicios
├── README.md                    # Documentación
├── .gitignore                   # Archivos ignorados por Git
│
├── webapp/                      # Aplicación Flask
│   ├── Dockerfile              # Imagen de la aplicación
│   ├── requirements.txt        # Dependencias Python
│   ├── run.py                  # Punto de entrada
│   ├── config.py               # Configuración de la app
│   │
│   ├── users/                  # Módulo de usuarios
│   │   ├── controllers/
│   │   │   └── user_controller.py
│   │   └── models/
│   │       ├── db.py
│   │       └── user_model.py
│   │
│   ├── utils/                  # Utilidades
│   └── web/                    # Templates y estáticos
│
├── mysql/                       # Base de datos
│   ├── Dockerfile              # Imagen de MySQL
│   └── init.sql                # Script de inicialización
│
└── nginx/                       # Servidor web
    ├── Dockerfile              # Imagen de Nginx
    └── nginx.conf              # Configuración del proxy


# API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/users` | Obtener todos los usuarios |
| POST | `/api/users` | Crear nuevo usuario |
| PUT | `/api/users/<id>` | Actualizar usuario |
| DELETE | `/api/users/<id>` | Eliminar usuario |


# Puertos

- **80**: HTTP (Nginx)
- **443**: HTTPS (Nginx)
- **3306**: MySQL
- **5000**: Flask (interno)


# Preguntas
  -  ¿Qué aprendió al integrar Docker, AWS y Prometheus?
     Aprendí a desplegar servicios de forma consistente con Docker, ejecutarlos en AWS y monitorearlos en tiempo real con Prometheus y Grafana para entender su rendimiento.

  -  ¿Qué fue lo más desafiante y cómo lo resolvería en un entorno real?
     Lo más desafiante fue la configuración y comunicación entre los servicios. En un entorno real usaría automatización (IaC), mejores prácticas de redes y despliegues escalables para evitar fallos.

  -  ¿Qué beneficio aporta la observabilidad en el ciclo DevOps?
     La observabilidad permite detectar problemas antes de que afecten al usuario, mejorar el uso de recursos y tomar decisiones rápidas basadas en métricas reales.

# Urls Importantes
- Aplicación: https://192.168.50.3
- Instancia en AWS: https://54.197.30.184
- Prometheus: http://192.168.50.3:9090
- Grafana: http://192.168.50.3:3000
- Métricas aplicación: http://192.68.50.3/metrics
- Métricas de hardware(Node exporter): http://192.168.50.3:9100
- Metricas de base de datos: http://192.168.50.3:9104