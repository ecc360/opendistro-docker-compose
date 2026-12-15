# opendistro-docker-compose

Despliegue con Docker Compose de un clúster de **Open Distro for Elasticsearch 1.13.2** de tres nodos, con **Kibana** y seguridad TLS (transporte y HTTP) mediante certificados autofirmados generados localmente.

## Tecnologías

- Docker y Docker Compose (formato `3.8`)
- Open Distro for Elasticsearch `amazon/opendistro-for-elasticsearch:1.13.2`
- Open Distro Kibana `amazon/opendistro-for-elasticsearch-kibana:1.13.2`
- OpenSSL (generación de la CA y certificados de nodo)

## Estructura del repositorio

```
.
├── docker-compose.yml        # Define es-node1, es-node2, es-node3 y kibana
├── config/
│   ├── cluster.conf          # Variables comunes del clúster (env_file)
│   ├── elasticsearch.yml     # Configuración de Elasticsearch + plugin de seguridad
│   └── kibana.yml            # Configuración de Kibana (conexión, multitenancy, TLS)
├── certs/
│   ├── README.md             # Instrucciones de generación de certificados
│   ├── ssl_creation.sh       # Script que genera la CA raíz y los certificados de nodo
│   ├── local.es.ext          # Extensiones X.509 (SAN DNS: local.es)
│   └── *.pem / *.key         # CA raíz y certificados de node1..node3
├── docker_settings.png       # Referencia de recursos asignados a Docker Desktop
└── LICENSE                   # Apache License 2.0
```

## Arquitectura

| Servicio | Contenedor | Puerto host → contenedor | Datos persistentes (host) |
|----------|------------|--------------------------|---------------------------|
| Nodo 1 | `es-node1` | `9200 → 9200` | `/opt/data/elasticsearch1` |
| Nodo 2 | `es-node2` | (no publicado) | `/opt/data/elasticsearch2` |
| Nodo 3 | `es-node3` | `8086 → 9200` | `/opt/data/elasticsearch3` |
| Kibana | `odfe-kibana` | `5601 → 5601` | — |

- Todos los servicios comparten la red bridge `elastic`.
- Cada nodo de Elasticsearch tiene un límite de memoria de 2 GB y heap JVM de 1 GB (`-Xms1g -Xmx1g`).
- `es-node1` es el nodo maestro inicial (`cluster.initial_master_nodes=es-node1`); el descubrimiento se hace con `discovery.seed_hosts` entre los tres nodos.
- Kibana se conecta a `https://es-node1:9200` y expone su interfaz también sobre HTTPS.

## Requisitos previos

- Docker y Docker Compose instalados.
- Memoria suficiente para Docker: los tres nodos pueden consumir hasta 2 GB cada uno. La imagen `docker_settings.png` muestra una configuración de referencia en Docker Desktop (4 CPU, 6 GB de RAM).
- OpenSSL y Bash para generar los certificados.
- En Linux, permisos para crear los directorios de datos en `/opt/data/`.

## Instalación y despliegue

1. **Generar los certificados** (CA raíz y certificados para `node1`, `node2` y `node3` con CN `local.es`):

   ```bash
   cd certs
   ./ssl_creation.sh
   cd ..
   ```

   El script crea `root-ca.key`/`root-ca.pem` (válido 1825 días) y `nodeN.key`/`nodeN.pem` firmados por esa CA, y elimina los archivos intermedios (`.csr`, `.srl`).

2. **Preparar los directorios de datos** en el host:

   ```bash
   sudo mkdir -p /opt/data/elasticsearch1 /opt/data/elasticsearch2 /opt/data/elasticsearch3
   ```

3. **Levantar el clúster**:

   ```bash
   docker compose up -d
   ```

4. **Verificar**:

   ```bash
   docker compose ps
   curl -k -u <USUARIO>:<PASSWORD> https://localhost:9200/_cluster/health?pretty
   ```

   Kibana queda disponible en `https://localhost:5601`.

Para detener el entorno:

```bash
docker compose down
```

## Configuración

### `config/cluster.conf`

| Variable | Valor | Descripción |
|----------|-------|-------------|
| `cluster.name` | `docker-cluster` | Nombre del clúster |
| `cluster.initial_master_nodes` | `es-node1` | Nodo maestro inicial |
| `bootstrap.memory_lock` | `true` | Junto con `ulimits.memlock`, evita el swapping |
| `ES_JAVA_OPTS` | `-Xms1g -Xmx1g` | Heap de la JVM (se recomienda ~50 % de la RAM disponible) |

### `config/elasticsearch.yml`

- TLS en transporte y en HTTP con los archivos montados como `esnode.pem`, `esnode.key` y `root-ca.pem`.
- `enforce_hostname_verification: false` en transporte.
- Certificados de demostración deshabilitados (`allow_unsafe_democertificates: false`).
- Nodos autorizados por DN: `CN=local.es*`.
- Auditoría en índice interno (`audit.type: internal_elasticsearch`) sin categorías REST/transporte deshabilitadas.
- API REST de seguridad habilitada para los roles `all_access` y `security_rest_api_access`.
- Umbral de disco de asignación de shards deshabilitado (`cluster.routing.allocation.disk.threshold_enabled: false`).

### `config/kibana.yml`

- Conexión a `https://es-node1:9200` con `ssl.verificationMode: none`.
- Usuario y contraseña de conexión a Elasticsearch definidos en el propio archivo (`elasticsearch.username` / `elasticsearch.password`).
- Multitenancy habilitada (tenants preferidos: `Private`, `Global`) y rol de solo lectura `kibana_read_only`.
- HTTPS en Kibana usando el certificado de `node1`.

## Notas y consideraciones

- **Credenciales por defecto**: `config/kibana.yml` usa las credenciales por defecto del plugin de seguridad de Open Distro. Cámbielas (y el usuario interno correspondiente) antes de cualquier uso fuera de un entorno local.
- **Llaves privadas en el repositorio**: aunque `.gitignore` excluye `*.key` y `*.pem`, el repositorio contiene versionadas la llave de la CA raíz y las de los nodos. Regenere los certificados con `ssl_creation.sh` para cualquier despliegue y no reutilice las llaves publicadas.
- Los certificados se emiten para el nombre `local.es`; Kibana desactiva la verificación del certificado de Elasticsearch, por lo que esta configuración está orientada a desarrollo y pruebas.
- Open Distro for Elasticsearch está descontinuado; para nuevos despliegues se recomienda evaluar OpenSearch.
- Las rutas de datos `/opt/data/elasticsearchN` son rutas absolutas del host; ajústelas según el sistema donde se despliegue.

## Recursos

- https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/

## Licencia

Apache License 2.0. Ver [LICENSE](LICENSE).
