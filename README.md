# ELK Stack con docker-compose: logs centralizados para cualquier equipo

## El problema: logs dispersos

En cualquier equipo de desarrollo, los logs terminan esparcidos: archivos en servidores,
salida de consola, contenedores efímeros. Cuando algo falla en producción, encontrar la causa
se vuelve una búsqueda a ciegas entre decenas de fuentes.

ELK resuelve esto centralizando, indexando y visualizando todos los logs en un solo lugar.

## Componentes

| Componente      | Rol |
|-----------------|-----|
| **Elasticsearch** | Motor de búsqueda e indexación. Guarda los logs y permite consultarlos a alta velocidad. |
| **Logstash**     | Pipeline de procesamiento. Recibe logs, los parsea (grok), los transforma y los envía a Elasticsearch. |
| **Kibana**       | Interfaz visual. Dashboards, gráficas y búsquedas sobre los datos en Elasticsearch. |

```
  tus logs  -->  Logstash  -->  Elasticsearch  -->  Kibana
                  (parsea)       (indexa)           (visualiza)
```

## Requisitos

- Docker y docker-compose instalados.

## Cómo usar

### 1. Levantar los servicios

```bash
docker-compose up -d
```

La primera vez descargará las imágenes (~1-2 GB). Espera a que Elasticsearch esté listo
(unos 30-60 segundos). Verifica con:

```bash
curl http://localhost:9200
```

### 2. Probar con datos de ejemplo

Envía las líneas del archivo `sample-data/nginx-sample.log` a Logstash vía stdin
usando el modo interactivo del contenedor:

```bash
docker exec -i logstash /usr/share/logstash/bin/logstash -f /usr/share/logstash/pipeline/logstash.conf < sample-data/nginx-sample.log
```

Verás cada línea parseada en la salida (formato rubydebug) antes de ser indexada.

### 3. Explorar en Kibana

Abre http://localhost:5601 en tu navegador.

1. Ve a **Management > Stack Management > Index Patterns**.
2. Crea un index pattern con `nginx-logs-*`.
3. Selecciona `@timestamp` como campo de tiempo.
4. Ve a **Discover** para explorar los logs y hacer búsquedas.

### 4. Detener

```bash
docker-compose down
```

## Estructura del repo

```
.
├── docker-compose.yml              # Servicios: ES + Logstash + Kibana
├── logstash/
│   └── logstash.conf               # Pipeline: stdin -> grok -> ES
├── sample-data/
│   └── nginx-sample.log            # Datos de prueba (logs nginx falsos)
└── README.md
```

## Personalizar

- **Añadir más fuentes de logs**: agrega inputs en `logstash/logstash.conf` (beats, tcp, file).
- **Nuevos patrones grok**: edita la sección `filter` para parsear formatos propios.
- **Alertas y dashboards**: en Kibana puedes crear visualizaciones, dashboards y reglas de alerta.

## Notas

- Este setup usa `xpack.security.enabled=false` — **solo para desarrollo local**. En producción,
  habilita seguridad, TLS y autenticación.
- Elasticsearch corre como nodo único (`discovery.type=single-node`). Para clústeres reales,
  configura múltiples nodos con `discovery.seed_hosts`.
