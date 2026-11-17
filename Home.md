# kut.nz: acortador de URLs escalable en AWS

**Propuesta del proyecto final (versión 2, actualizada)**  
Infraestructura para el Desarrollo Continuo · Prof. Luis Eduardo Estrada Rodríguez  
Rodrigo Martín del Campo Arroyo (744661) · Juan Pablo del Muro Quintero (737921) · Luisa Ikram Zaldívar Procel (743709)  
17 de noviembre de 2026

## 0. Qué cambió respecto a la propuesta del 4 de octubre

La propuesta original se llamaba **Shortly**. El proyecto ya está construido y desplegado como **kut.nz** (https://kut.nz). Lo hicimos en paralelo para la materia de Diseño de Sistemas Escalables y ahí se tomaron decisiones de arquitectura distintas a las del plan. Esta versión describe el sistema real y ajusta el plan a los requisitos del proyecto final de esta materia. Seguimos en **AWS y GitHub**, no en Azure DevOps. Cada requisito de Azure DevOps tiene un equivalente en GitHub (sección 12).

| Tema | Propuesta del 4 de octubre | Ahora | Por qué |
| --- | --- | --- | --- |
| Nombre y dominio | Shortly, sho.rt | kut.nz (dominio real en Route 53) | Es el nombre con el que se publicó |
| Backend | Node.js + TypeScript + Fastify | Python 3.12 + FastAPI | Es lo que se construyó; tiene 35 pruebas y 82 % de cobertura |
| Frontend | React + Vite en S3 | SPA en JavaScript sin framework; los archivos estáticos se sirven desde S3 + CloudFront | No requiere compilación; carga más rápido |
| Cómputo | ECS Fargate | Auto Scaling Group de EC2 detrás de un ALB | Más barato por hora para encenderlo solo cuando se usa |
| Analítica | SQS + Lambda | SQS + un worker en el mismo contenedor | Una sola imagen Docker para la API y el worker |
| Ambientes | Dev, QA y Prod | **Dev y Prod**, con aprobación antes de Prod | La rúbrica pide Dev y Prod; un tercer stack duplicaría el costo |
| Ramas | GitFlow-lite (develop, main) | **GitHub Flow** (feature/* → main por PR) + ambientes | Un merge recorre Dev → aprobación → Prod en un solo pipeline, como en la demo |
| Repositorios | Uno (`shortly`) | **Tres**: `kutnz-backend`, `kutnz-frontend`, `kutnz-infra` | La rúbrica pide repos de backend, frontend e infraestructura |
| APM | X-Ray | **Sentry** (lo usamos en la Práctica 10) | Muestra trazas, errores y mensajes sin agentes extra en AWS |
| Métricas | Container Insights | CloudWatch: CPU, memoria (agente de CloudWatch en Dev) y requests del ALB | Equivalente a las métricas del App Service Plan |
| Plan de trabajo | Issues sueltos | Jerarquía **Epic → PBI → Historia → Tarea** con sub-issues | La rúbrica pide PBI, historias y tareas |
| Docker Compose y Kubernetes | Ambiente local y minikube | Se quitan del alcance; en local se usa `scripts/dev_server.py` | No los pide el proyecto final; ya se cubrieron en las prácticas |

**Regla del proyecto:** el repositorio original `ikramzaldivar/kutnz` (Sistemas Escalables) y el stack de AWS que despliega **no se modifican**. Todo lo de esta materia se **agrega** en repositorios nuevos, que parten de una copia del código.

## 1. Descripción del proyecto

kut.nz es un acortador de URLs, como Bitly, con estética tipo Linktree. Un visitante pega un enlace largo y obtiene uno corto (`kut.nz/k7m2xqp`) con su QR. Cuando alguien abre el enlace corto, el sistema responde con una redirección 302 y registra el clic de forma asíncrona.

### Funcionalidades

- **Sin cuenta:** acortar un enlace y obtener su QR, con un límite de 10 enlaces por hora por IP.
- **Con cuenta (Cognito):**
  - alias personalizado, editar el destino, caducidad, límite de clics y contraseña;
  - panel "Mis enlaces" con búsqueda y clics en vivo;
  - métricas por día, país, dispositivo, navegador, sistema operativo y origen, además de visitantes únicos.
- **Vista previa:** con `+` al final (`kut.nz/abc1234+`) se ve el destino sin redirigir.
- **Moderación:** reportes públicos y un panel de administración para desactivar enlaces y bloquear dominios o usuarios.
- **Seguridad:** solo se aceptan destinos http/https, se consulta Google Safe Browsing y hay una lista de dominios bloqueados.
- **Privacidad:** no se guardan IPs; los visitantes únicos se cuentan con un HMAC cuya sal cambia cada día.
- **API REST** documentada con Swagger en `/api/docs`.

### Requisitos no funcionales (medidos con k6 en noviembre de 2026)

| Requisito | Meta | Resultado medido |
| --- | --- | --- |
| Latencia de redirección | p95 < 50 ms en el servidor | 4.9 ms p95 a 400 req/s con 4 instancias |
| Escalabilidad | Escalado horizontal | ASG de 2 a 6 instancias; 0 errores en 165 587 requests |
| Disponibilidad | 2 zonas de disponibilidad | Si cae una zona, el sistema se recupera solo |
| Límite de clics exacto | Exactamente N redirecciones | 1 000 visitas simultáneas a un enlace con máximo 100 → exactamente 100 |
| Calidad | Cobertura ≥ 80 % | 35 pruebas en verde, **82 %** de cobertura (app + worker) |

## 2. Componentes y sus métodos

El backend es una sola aplicación FastAPI organizada en módulos con una responsabilidad cada uno. El worker usa la misma imagen Docker con otro comando.

| Componente | Módulo | Responsabilidad | Métodos principales |
| --- | --- | --- | --- |
| API y redirección | `app/main.py` | Rutas REST, redirección, vista previa, contraseña y cabeceras de seguridad | `create_link`, `list_links`, `patch_link`, `delete_link`, `link_stats`, `visit`, `preview`, `resolve` |
| Enlaces | `app/links.py` | Reglas de negocio: crear, editar, borrar, listar, estado (activo, caducado, agotado) | `create`, `get_owned`, `update`, `delete`, `list_for`, `status_of` |
| Códigos | `app/codes.py` | Códigos aleatorios de 7 caracteres (31 símbolos) y reglas de alias | `generate_code`, `normalize`, `validate_alias` |
| Validación | `app/urls.py`, `app/security.py` | Validar el destino, contraseñas argon2, Safe Browsing | `validate_target`, `check_target`, `hash_password` |
| Usuarios | `app/auth.py` | JWT de Cognito (RS256 + JWKS), grupo `admin` | `optional_user`, `require_user`, `require_admin` |
| Caché | `app/cache.py` | Cache-aside en Valkey, rate limiting, idempotencia, circuit breaker | `get_link`, `put_link`, `invalidate`, `hit` |
| Datos | `app/store.py` | Acceso a DynamoDB; límite de clics atómico | `create_link`, `get_link`, `update_link`, `consume_limited_click`, `get_stats` |
| Analítica | `app/clicks.py`, `worker/worker.py` | Construir y publicar el evento de clic en SQS; agregarlo en el worker | `build_event`, `publish`, `process` |
| APM (**nuevo**) | `apm.py` | Inicializa Sentry y envuelve `app.main:app` sin modificarlo | `init_sentry`, middleware `X-Kut-Version` |

### Endpoints de la API REST (prefijo `/api/v1`, respuestas en `{"data": ...}`)

| Método | Ruta | Descripción | Auth |
| --- | --- | --- | --- |
| POST | /links | Crear un enlace (acepta `Idempotency-Key`) | Opcional |
| GET | /links | Listar mis enlaces (búsqueda y orden) | Sí |
| GET / PATCH / DELETE | /links/{code} | Ver, editar o borrar un enlace propio | Sí |
| GET | /links/{code}/qr.png · qr.svg | QR del enlace | No |
| GET | /links/{code}/stats | Métricas del enlace | Sí |
| POST | /reports | Reportar un enlace | No |
| GET | /admin/reports | Ver reportes | Admin |
| POST | /admin/links/{code}/disable · enable | Desactivar o reactivar un enlace | Admin |
| POST / DELETE | /admin/blocked-domains | Bloquear o desbloquear un dominio | Admin |
| POST / DELETE | /admin/blocked-users | Bloquear o desbloquear un usuario | Admin |
| GET | /config · /me | Configuración pública y usuario actual | No · Sí |
| GET | /{code} · /{code}+ | Redirección 302 o vista previa (fuera de `/api`) | No |
| GET | /healthz · /readyz | Salud para el ALB y para los smoke tests | No |

Quien no es dueño de un enlace recibe 404, no 403, para no revelar qué códigos existen.

### Diagrama de clases

![Diagrama de clases y módulos de kut.nz](diagramas/clases.png)

*Entidades (azul marino), capa web (azul), lógica (naranja), acceso a datos (verde) y el módulo nuevo de APM (morado).*

## 3. Stack tecnológico

| Capa | Tecnología | Por qué |
| --- | --- | --- |
| Backend | Python 3.12, FastAPI, uvicorn, pydantic-settings | API rápida con validación y documentación OpenAPI automática |
| Frontend | SPA en JavaScript sin framework (`index.html`, `app.js`, `pages.js`, `kut.css`) | Sin paso de compilación; se publica tal cual en S3 |
| Base de datos | Amazon DynamoDB on-demand (3 tablas, PITR) | Búsqueda por clave en milisegundos y escalado automático |
| Caché | ElastiCache Valkey | Las redirecciones más visitadas se responden desde memoria |
| Autenticación | Amazon Cognito | Usuarios y JWT sin implementar seguridad desde cero |
| Cola | Amazon SQS + DLQ | Registrar clics sin hacer lenta la redirección |
| Cómputo | EC2 Auto Scaling Group (t3.small, Amazon Linux 2023 + Docker) detrás de un ALB | Escalado por CPU y por requests; despliegue con instance refresh |
| Borde | Route 53, CloudFront, AWS WAF, ACM, S3 | HTTPS, CDN para los archivos estáticos y protección contra abuso |
| Contenedores | Docker; imagen publicada en **Docker Hub**, con copia en ECR para las instancias | La imagen versionada se construye una vez y se promueve entre ambientes |
| Infraestructura como código | Terraform (proveedor AWS) | Crear los mismos recursos en cada ambiente |
| CI/CD | GitHub Actions con **Environments** (`dev`, `prod`, `infra`) y revisores obligatorios | Pipelines con aprobación antes de Prod |
| Conexión con AWS | OIDC de GitHub → rol IAM por ambiente | Equivalente a una *service connection*, sin llaves de acceso guardadas |
| Pruebas | pytest, moto (DynamoDB y SQS simulados), fakeredis, pytest-cov | Pruebas sin depender de AWS, con reporte JUnit y de cobertura |
| APM | Sentry (SDK de Python con integración de FastAPI) | Trazas, errores y mensajes por ambiente |
| Métricas y logs | CloudWatch (dashboard, alarmas, Logs), agente de CloudWatch para la memoria | CPU, memoria y requests del ambiente |
| Plan de trabajo | GitHub Projects + Wiki | Tablero, backlog y documentación |

## 4. Repositorios

| Repositorio | Contenido | Origen |
| --- | --- | --- |
| `ikramzaldivar/kutnz` | Proyecto de Sistemas Escalables | **Solo lectura**; no se modifica |
| `ikramzaldivar/kutnz-backend` | `app/`, `worker/`, `tests/`, `Dockerfile`, `requirements*.txt` + **`apm.py`** + pipeline | Copia de `kutnz` y agregados de esta materia |
| `ikramzaldivar/kutnz-frontend` | `static/`: SPA, íconos y manifest + pipeline | Copia de `kutnz/app/static` |
| `ikramzaldivar/kutnz-infra` | Terraform: `modules/kutnz`, `envs/dev`, `bootstrap/` (OIDC, roles y estado) + pipeline | Copia organizada de `kutnz/infra` más los agregados de Dev |

**Qué se agrega sin tocar el código original:**

- **Backend:**
  - `apm.py`: inicializa Sentry, agrega la cabecera `X-Kut-Version` con el commit y reexporta `app.main:app`;
  - el `CMD` del Dockerfile apunta a `apm:app`;
  - `pytest-cov` en `requirements-dev.txt`.
- **Frontend:** el pipeline y un `package.json` mínimo para validar la sintaxis de JS/HTML.
- **Infra:** lo mismo que `kutnz/infra`, organizado como módulo y con variables para un ambiente más chico. Se agregan:
  - el agente de CloudWatch para la memoria;
  - la zona `dev.kut.nz`;
  - instance refresh que lanza la instancia nueva antes de quitar la anterior;
  - los archivos estáticos dejan de subirse desde Terraform (los sube el pipeline de frontend);
  - los roles OIDC.

`index.html` se sirve desde FastAPI. Los archivos que cambian la interfaz (`app.js` para textos y comportamiento, `kut.css` para estilos, `pages.js` para las páginas de vista previa y error, e íconos) los publica el pipeline de frontend en `/static/*` de S3.

## 5. Recursos que se van a crear (diagrama de infraestructura)

![Infraestructura de kut.nz en AWS: Dev, Prod y CI/CD](diagramas/infraestructura.png)

*Diagrama de infraestructura: el stack de Prod existente, el stack nuevo de Dev y los recursos de CI/CD.*

**Flujo de una visita:**

1. Route 53 resuelve el dominio.
2. AWS WAF filtra la petición.
3. CloudFront sirve `/static/*` desde S3 y manda lo demás al ALB.
4. El ALB reparte entre las instancias EC2.
5. La API busca el código en Valkey; si no está, lo lee de DynamoDB y lo guarda en caché.
6. La API responde 302 y publica el clic en SQS.
7. El worker agrega las métricas en DynamoDB.

| Recurso | Prod (kut.nz) | Dev (dev.kut.nz) |
| --- | --- | --- |
| Origen | Stack existente, Terraform de `kutnz` (sin cambios) | **Nuevo**, `kutnz-infra/envs/dev` |
| Route 53 + ACM | `kut.nz` | Registros `dev.kut.nz` en la misma zona |
| WAF + CloudFront + S3 | Sí | Sí (mismas reglas) |
| VPC | 10.20.0.0/16, 2 AZ, 1 NAT | 10.30.0.0/16, 2 AZ, 1 NAT |
| ALB + Auto Scaling Group | t3.small, de 2 a 6 instancias | t3.small, de 1 a 2 instancias |
| ElastiCache Valkey | Multi-AZ con failover | 1 nodo |
| DynamoDB, SQS + DLQ, Secrets Manager | Sí | Sí, con prefijo `kutnz-dev-` |
| Cognito | User pool de prod | User pool propio (usuarios de prueba) |
| CloudWatch | Dashboard, 4 alarmas, logs | Dashboard + **memoria con el agente de CloudWatch** |
| ECR | `kutnz` | `kutnz-dev` |
| Costo aproximado encendido | 0.16 USD/h | 0.10 USD/h |

**Recursos de CI/CD (`kutnz-infra/bootstrap`, se aplican una sola vez):**

- un proveedor OIDC de GitHub y tres roles IAM:
  - `kutnz-gh-dev`: ECR `kutnz-dev`, ASG `kutnz-dev-app`, S3 y CloudFront de Dev;
  - `kutnz-gh-prod`: ECR `kutnz`, ASG `kutnz-app`, S3 y CloudFront de Prod, solo las acciones necesarias;
  - `kutnz-gh-infra-plan` (solo lectura, en los PR) y `kutnz-gh-infra-apply` (environment `infra`): Terraform de Dev;
- un bucket S3 para el estado de Terraform, con bloqueo.

Cada rol solo se puede asumir desde su repositorio y su Environment de GitHub.

Prod se enciende y se apaga como siempre con `scripts/deploy.sh` del repo `kutnz`. El pipeline **no aplica Terraform sobre Prod**. Lee de la plantilla de lanzamiento del ASG qué imagen de ECR descargan las instancias, publica ahí la imagen nueva y lanza un *instance refresh*. Así funciona sin importar con qué etiqueta se haya encendido el stack. La distribución de CloudFront se encuentra por su dominio y el bucket por su origen `static`, porque esos nombres cambian si el stack se recrea.

## 6. Ambientes y diagrama de deployment

![Pipelines de GitHub Actions y ambientes](diagramas/deployment.png)

*Diagrama de deployment: los pipelines de backend, frontend e infraestructura, y los ambientes Dev y Prod.*

### Pipeline de backend (`kutnz-backend/.github/workflows/pipeline.yml`)

1. **Build** (en cada PR y en cada push a main): instala las dependencias y construye la imagen Docker.
2. **UAT:** `pytest --junitxml --cov` ejecuta las 35 pruebas y genera los reportes JUnit y de cobertura. El resultado se publica en la ejecución con `dorny/test-reporter` y en el resumen del job. Si la cobertura baja de 80 %, el pipeline falla.
3. **Publicar** (solo en main):
   - sube la imagen a Docker Hub (`ikramzaldivar/kutnz-api:sha-<commit>`);
   - la copia al ECR de Dev (la etiqueta que usa su plantilla de lanzamiento).
4. **Deploy Dev** (environment `dev`, automático):
   - inicia un *instance refresh* del ASG de Dev y espera a que termine;
   - el smoke test revisa `https://dev.kut.nz/healthz` y la cabecera `X-Kut-Version`.
5. **Aprobación** (environment `prod`): el pipeline se detiene hasta que otro integrante del equipo lo aprueba. Es la "post-aprobación" de Dev y la "pre-aprobación" de Prod.
6. **Deploy Prod:**
   - promueve la **misma imagen** al ECR de Prod;
   - hace el *instance refresh* sin tiempo fuera (mínimo 50 % sano) y el mismo smoke test en `https://kut.nz`;
   - pone el tag `vX.Y.Z` al commit.

### Pipeline de frontend (`kutnz-frontend/.github/workflows/pipeline.yml`)

1. **Build:**
   - `node --check` a cada archivo JS;
   - valida el HTML y el `manifest.json`;
   - empaqueta `static/` como artefacto.
2. **Deploy Dev** (environment `dev`):
   - `aws s3 sync` al bucket de Dev con `Cache-Control: max-age=60`;
   - invalidación de `/static/*` en CloudFront.
3. **Aprobación** (environment `prod`).
4. **Deploy Prod:** el mismo artefacto, al bucket y la distribución de Prod.

### Pipeline de infraestructura (`kutnz-infra/.github/workflows/terraform.yml`)

- **En cada PR:**
  - `terraform fmt -check`, `validate` y `checkov`;
  - `terraform plan` de `envs/dev`, publicado como comentario en el PR.
- **Al hacer merge** (environment `infra` con aprobación): `terraform apply`.
- **Encender y apagar Dev:** un `workflow_dispatch` con la opción `apply` o `destroy`, para encender Dev solo cuando se usa.

### Ambientes

| Ambiente | URL | Disparador | Aprobación |
| --- | --- | --- | --- |
| Local | http://localhost:8000 | `python scripts/dev_server.py` (moto + fakeredis) | — |
| Dev | https://dev.kut.nz | Merge a `main` | Automático |
| Prod | https://kut.nz | Después de Dev con el smoke test en verde | Un revisor del equipo (environment `prod`) |

### Secretos y *service connections* (equivalentes en GitHub)

| Azure DevOps | En este proyecto |
| --- | --- |
| Service connection a Azure | OIDC de GitHub Actions → rol IAM por ambiente (`AWS_ROLE_ARN` como variable del environment) |
| Service connection a Docker Hub | Secrets `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` (token de acceso, no la contraseña) |
| Variable groups | Variables de cada Environment: `AWS_ROLE_ARN`, `ASG_NAME`, `PUBLIC_URL` / `PUBLIC_HOST` |
| Approvals and checks | *Required reviewers* en los environments `prod` e `infra` |
| APM | Secret `SENTRY_DSN`; el ambiente se detecta con `KUT_PUBLIC_HOST` |

## 7. Estrategia de ramas y pull requests

![Estrategia de ramas](diagramas/ramas.png)

*GitHub Flow: cada cambio sale de main en su propia rama y vuelve por pull request.*

| Rama | Propósito | Se fusiona a |
| --- | --- | --- |
| `main` | Lo que está en Prod (y antes en Dev). Cada release lleva un tag `vX.Y.Z` | — |
| `feature/<issue>-<descripcion>` | Una historia o tarea, por ejemplo `feature/42-boton-copiar` | `main` por PR |
| `fix/<issue>-<descripcion>` | Corrección de un bug | `main` por PR |
| `hotfix/<descripcion>` | Corrección urgente en Prod: mismo flujo, con prioridad | `main` por PR |

- `main` está protegida en los tres repos con una *ruleset*:
  - no se permite push directo ni force push;
  - PR obligatorio con **1 aprobación** de otra persona;
  - los checks de CI deben pasar.
- Cada PR se liga a su tarea con `Closes #n`, así la tarjeta del tablero pasa a Done al hacer merge y los commits quedan relacionados con el work item.
- Los commits siguen Conventional Commits (`feat:`, `fix:`, `test:`, `ci:`, `docs:`) y las versiones, Semantic Versioning.
- Cambiamos GitFlow por GitHub Flow porque, con solo Dev y Prod, la rama `develop` duplicaba a `main`. Con GitHub Flow, un merge recorre todo el camino Dev → aprobación → Prod, que es lo que se muestra en la presentación.

## 8. Pruebas unitarias (UAT) y cobertura

Las pruebas usan pytest. moto simula DynamoDB y SQS, y fakeredis simula Valkey, así que no dependen de AWS. Hoy hay **35 pruebas en verde y 82 % de cobertura** (medida el 17 de noviembre de 2026 con pytest-cov sobre `app/` y `worker/`).

| Área | Casos de prueba |
| --- | --- |
| Códigos y alias | Longitud y alfabeto, alias válidos e inválidos, palabras reservadas, `--` |
| Validación de destinos | Solo http/https, sin credenciales en la URL, no puede apuntar a kut.nz, dominios bloqueados |
| Enlaces | Crear, editar, borrar; alias repetido (409); enlace ajeno (404); invalidar la caché al editar |
| Redirección | 302 con `no-store`, 404 si no existe, 410 si caducó, se agotó o fue desactivado; vista previa con `+`; contraseña |
| Límite de clics | 80 visitas concurrentes a un enlace con límite → exactamente el límite |
| Abuso | Rate limiting anónimo, idempotencia, los bots no consumen clics |
| Caché | Fail-open con circuit breaker cuando Redis falla |
| Analítica | Evento publicado en SQS y agregación del worker por dimensión |

**Meta:** mantener la cobertura en 80 % o más; el pipeline falla con `--cov-fail-under=80`. Cada ejecución publica el reporte JUnit y el de cobertura en la página de la ejecución y como artefacto.

## 9. Dockerfile y Docker Hub

La imagen se basa en `python:3.12-slim` y corre con un usuario sin privilegios (uid 10001). La misma imagen sirve para la API (`uvicorn apm:app`) y para el worker (`python -m worker.worker`).

| Repositorio | Tags |
| --- | --- |
| `ikramzaldivar/kutnz-api` (Docker Hub, público como los repos) | `sha-<commit>` en cada build de main; `vX.Y.Z` al aprobar Prod |
| ECR `kutnz-dev` / `kutnz` | La etiqueta que descarga la plantilla de lanzamiento de cada ambiente |

La imagen se construye **una sola vez** y se promueve de Dev a Prod sin reconstruirse. Así, Prod corre exactamente lo que se probó en Dev.

## 10. Monitoreo, logging y APM

**APM con Sentry** (proyecto `kutnz-backend`, environments `dev` y `prod`):

- **Trazas:** la integración de FastAPI crea una transacción por request, con spans de las llamadas HTTP salientes (Safe Browsing) y de Redis. `traces_sample_rate` es 1.0 en Dev y 0.2 en Prod.
- **Errores:** cada excepción no controlada (500) se envía con su stack trace, el request y el commit (`release = sha`).
- **Mensajes:** los `log.warning` y `log.error` que ya existen (por ejemplo, el circuit breaker de la caché o una falla de Safe Browsing) llegan como logs y eventos de Sentry.
- **Para la demo:** en Dev se activa la variable `KUT_APM_DEMO=1`, que agrega `GET /_apm/error` y `GET /_apm/message` desde `apm.py` para generar un error y un mensaje a propósito. En Prod esa variable no existe.

**Métricas en la consola de AWS (CloudWatch):**

| Métrica | Fuente | Dónde se ve |
| --- | --- | --- |
| CPU | `AWS/EC2 CPUUtilization` por ASG | Dashboard `kutnz-dev` y `kutnz` |
| Memoria | `CWAgent mem_used_percent` (agente de CloudWatch en el `user_data` de Dev) | Dashboard `kutnz-dev` |
| Requests | `AWS/ApplicationELB RequestCount` y `TargetResponseTime` p50/p95/p99 | Ambos dashboards |
| Errores | `HTTPCode_Target_5XX_Count`, mensajes en la DLQ | Alarmas con aviso por SNS |

**Logs:** los contenedores de la API y del worker envían sus logs a CloudWatch Logs con el driver `awslogs`, un stream por instancia.

## 11. Plan de trabajo (GitHub Projects)

Reutilizamos el tablero de la propuesta (https://github.com/users/ikramzaldivar/projects/1) con estos cambios:

- se renombra a **kut.nz**;
- se liga a los tres repos nuevos;
- los 31 issues de Shortly se cierran como "no planeado (reemplazado)", con un comentario que apunta a su equivalente;
- el repo `shortly` se archiva.

Los work items siguen la jerarquía de Azure Boards usando **sub-issues** de GitHub y una etiqueta de tipo:

- **Epic** (`type:epic`) → **PBI** (`type:pbi`) → **Historia de usuario** (`type:story`, con criterios de aceptación) → **Tarea** (`type:task`).
- Campos del Project: Status (Backlog, To Do, In Progress, In Review, Done), Sprint (iteración), Estimación (puntos) y Repo.
- Cada PR cierra su tarea con `Closes #n`; así cada commit queda ligado a un work item.

### Sprints

| Sprint | Fechas | Objetivo | Estado |
| --- | --- | --- | --- |
| 1–6 | 5 de octubre al 15 de noviembre | Aplicación kut.nz completa en AWS (desarrollada en el repo `kutnz`) | Hecho |
| 7 | 16 al 22 de noviembre | Repos nuevos, tablero, protección de ramas, pipeline de backend (build, UAT, Docker Hub), bootstrap OIDC, stack de Dev | En curso |
| 8 | 23 al 29 de noviembre | Pipeline de frontend, deploy a Prod con aprobación, Sentry, dashboard de CPU/memoria/requests, Wiki y ensayo de la demo | Planeado |

### Backlog

| Epic | PBI | Historias de usuario | Tareas | Sprint |
| --- | --- | --- | --- | --- |
| E1 Aplicación kut.nz | Enlaces cortos | Como visitante quiero acortar un enlace y obtener su QR | Códigos y alias · validación de destino · endpoint POST /links · QR | 1–2 ✔ |
| | Redirección rápida | Como visitante quiero que el enlace me lleve al destino en milisegundos | Caché en Valkey · 302/404/410 · vista previa `+` | 3 ✔ |
| | Cuentas y panel | Como usuario quiero administrar mis enlaces (editar, caducidad, límite, contraseña) | Cognito · JWT · PATCH/DELETE · panel "Mis enlaces" | 4 ✔ |
| | Métricas | Como usuario quiero ver mis clics por día, país y dispositivo | Publicar en SQS · worker · GET /stats | 5 ✔ |
| | Moderación | Como administrador quiero desactivar enlaces y bloquear dominios | Reportes · endpoints admin · WAF | 6 ✔ |
| E2 Repos y ramas | Repos separados | Como equipo queremos un repo por componente | Crear `kutnz-backend`, `kutnz-frontend` y `kutnz-infra` desde la copia de `kutnz` · README | 7 |
| | Protección de main | Como equipo queremos que todo cambio pase por PR revisado | Ruleset de main · plantilla de PR · CODEOWNERS · colaboradores | 7 |
| E3 Infraestructura | Terraform de Dev | Como equipo queremos un ambiente Dev idéntico a Prod pero más chico | Módulo `kutnz` · `envs/dev` · zona `dev.kut.nz` · agente de CloudWatch | 7 |
| | Conexión segura con AWS | Como pipeline quiero desplegar sin llaves guardadas | Bootstrap: OIDC + 3 roles + bucket de estado · environment `infra` | 7 |
| | Pipeline de Terraform | Como equipo queremos ver el plan en cada PR | fmt/validate/checkov · plan como comentario · apply con aprobación · encender/apagar | 7 |
| E4 Pipeline backend | Build y UAT | Como desarrollador quiero saber si mi PR rompe algo | Job build · pytest con JUnit + cobertura ≥ 80 % · reporte en la ejecución | 7 |
| | Imagen versionada | Como equipo queremos una imagen por commit | Docker Hub (`sha-`, `vX.Y.Z`) · ECR · secrets | 7 |
| | Despliegue Dev → Prod | Como equipo queremos promover a Prod solo lo aprobado | Deploy Dev + smoke · environment `prod` con revisor · deploy Prod + smoke · tag | 8 |
| E5 Pipeline frontend | Publicación de la SPA | Como usuario quiero ver los cambios de la interfaz en Dev y luego en Prod | Validar JS/HTML · S3 sync + invalidación en Dev · aprobación · Prod | 8 |
| E6 Observabilidad | APM | Como equipo queremos ver trazas, errores y mensajes por ambiente | `apm.py` con Sentry · DSN · endpoints de demo en Dev · alertas de Sentry | 8 |
| | Métricas | Como equipo queremos ver CPU, memoria y requests | Dashboard con memoria (CWAgent) · alarmas · capturas | 8 |
| E7 Entrega | Documentación | Como profesor quiero entender el proyecto desde la Wiki | Wiki (este documento) · diagramas · guion de la demo · ensayo | 8 |

## 12. Cómo se cumple cada requisito y guion de la demo

| Requisito (rúbrica) | Cómo lo cubrimos | Evidencia |
| --- | --- | --- |
| Acceso al proyecto (Azure DevOps) | Acceso al GitHub Project y a los 3 repos para el profesor (colaborador con lectura) | Invitación |
| Documentación de la propuesta en Wiki | Este documento en la Wiki de `kutnz-backend` | Página de la Wiki |
| Plan de trabajo (PBI, historias y tareas) | GitHub Project con Epic → PBI → Historia → Tarea ligados a PRs | Tablero |
| Ambientes Dev y Prod para backend y frontend | Environments `dev` y `prod` en ambos repos | Ejecuciones de los pipelines |
| Estrategia de ramas | GitHub Flow + ruleset, sin commits directos a main | Historial de PRs |
| Pipeline de backend (UAT y cobertura) | pytest con JUnit + cobertura ≥ 80 % | Pestaña de pruebas y resumen |
| Pipeline de frontend en ambos ambientes | S3 + CloudFront en Dev y en Prod | Ejecuciones |
| Cambio visible en Dev | https://dev.kut.nz | En vivo |
| Post-aprobación hacia Prod | Revisor obligatorio en el environment `prod` | Pantalla "Review deployments" |
| Cambio visible en Prod | https://kut.nz | En vivo |
| APM: trazas, errores y mensajes | Sentry: Traces, Issues, Logs | Consola de Sentry |
| Métricas: CPU, memoria, requests | Dashboard de CloudWatch | Consola de AWS |
| Terraform | Repo `kutnz-infra` (+ `kutnz/infra`, en el que se basa) | Repo |

**Guion de la demo (unos 10 minutos):**

1. Explicar el proyecto, la tecnología y la estrategia de ramas con los diagramas de esta Wiki.
2. Crear la rama `feature/<n>-cambio-demo` en `kutnz-frontend`, cambiar algo visible en `app.js` o `kut.css` y abrir el PR (`Closes #n`). El CI corre la validación.
3. Otro integrante aprueba el PR y se hace merge.
4. El pipeline despliega a Dev: abrir https://dev.kut.nz y ver el cambio. En `kutnz-backend` se muestra la pestaña de pruebas (35 pruebas, cobertura).
5. Aprobar el environment `prod` ("Review deployments" → Approve).
6. Abrir https://kut.nz y ver el cambio en Prod.
7. En Sentry, mostrar una traza de una redirección, un error generado con `/_apm/error` y un mensaje con `/_apm/message` en Dev.
8. En CloudWatch, mostrar CPU, memoria y requests en el dashboard `kutnz-dev`, además de CPU y requests de Prod.

## 13. Costos y riesgos

| Riesgo | Mitigación |
| --- | --- |
| Costo de dos stacks encendidos (unos 0.26 USD/h) | Se encienden solo para trabajar y para la demo (`workflow_dispatch destroy` en Dev, `deploy.sh destroy` en Prod); AWS Budgets avisa |
| El instance refresh tarda de 5 a 8 minutos | Encender los stacks antes de la demo; en Dev, la instancia nueva se lanza antes de quitar la anterior |
| Si se vuelve a correr `deploy.sh` del repo `kutnz`, sube su propia versión de `/static/*` | Después de encender Prod, volver a ejecutar el pipeline de frontend |
| Los IDs de S3 y CloudFront cambian al recrear el stack | El pipeline los descubre por nombre y alias en cada ejecución |
| El aprobador es la misma persona que hizo el cambio | La regla de main exige la aprobación de otra persona; el environment `prod` tiene como revisores a los otros dos integrantes |
| Agotar la cuota gratuita de Sentry | 20 % de muestreo de trazas en Prod |
