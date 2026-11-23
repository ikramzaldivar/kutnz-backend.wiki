# kut.nz: documento final del proyecto

**Proyecto final de Infraestructura para el Desarrollo Continuo**  
Prof. Luis Eduardo Estrada Rodríguez  
Rodrigo Martín del Campo Arroyo (744661) · Juan Pablo del Muro Quintero (737921) · Luisa Ikram Zaldívar Procel (743709)  
17 de noviembre de 2026

## 1. Resumen y enlaces

kut.nz es un acortador de URLs (como Bitly) desplegado en **AWS**. Para esta materia le construimos un ciclo completo de entrega continua:

- tres repositorios con estrategia de ramas y pull requests;
- pipelines de backend, frontend e infraestructura con ambientes **Dev** y **Prod** y aprobación antes de producción;
- imagen en Docker Hub;
- infraestructura como código con Terraform;
- APM con Sentry;
- métricas en CloudWatch.

El enunciado pide Azure DevOps y Azure Portal o Cloudflare. Nosotros usamos **GitHub** para el código, el tablero, la Wiki y los pipelines, y **AWS** para la nube. La sección 3 explica la equivalencia de cada pieza.

| Qué | Dónde |
| --- | --- |
| Tablero (backlog, PBI, historias y tareas) | https://github.com/users/ikramzaldivar/projects/1 |
| Wiki con la propuesta | https://github.com/ikramzaldivar/kutnz-backend/wiki |
| Repo de backend | https://github.com/ikramzaldivar/kutnz-backend |
| Repo de frontend | https://github.com/ikramzaldivar/kutnz-frontend |
| Repo de infraestructura (Terraform) | https://github.com/ikramzaldivar/kutnz-infra |
| Imagen en Docker Hub | https://hub.docker.com/r/ikramzaldivar/kutnz-api |
| Ambiente Dev | https://dev.kut.nz |
| Ambiente Prod | https://kut.nz |
| APM | Sentry, proyecto `iteso-ot/kutnz-backend` |
| Métricas | CloudWatch, dashboards `kutnz-dev` y `kutnz` (us-east-1) |

## 2. Descripción del proyecto

kut.nz recibe un enlace largo y devuelve uno corto (`kut.nz/k7m2xqp`) con su código QR. Cuando alguien abre el enlace corto, el sistema responde con una redirección **302** en milisegundos y registra el clic de forma asíncrona para las métricas.

- **Sin cuenta:** acortar enlaces y obtener su QR, con un límite de creaciones por hora por IP.
- **Con cuenta (Amazon Cognito):** alias personalizado, edición del destino, caducidad, límite de clics, contraseña, métricas y un panel "Mis enlaces".
- **Métricas por enlace:** por día, país, dispositivo, navegador, sistema operativo y origen, además de visitantes únicos.
- **Moderación:** reportes públicos y un panel de administración para desactivar enlaces y bloquear dominios o usuarios.
- **Privacidad:** no se guardan IPs; los visitantes únicos se cuentan con un HMAC cuya sal cambia cada día.
- **API REST** documentada con Swagger en `/api/docs`.

El sistema ya existía como proyecto de *Diseño de Sistemas Escalables*: 35 pruebas, 82 % de cobertura y pruebas de carga con k6 (0 errores en 165 587 requests, p95 de 4.9 ms en el servidor). Para esta materia **no modificamos ese repositorio ni su infraestructura**: partimos de una copia en repositorios nuevos y solo **agregamos** lo necesario para la entrega continua.

## 3. Descripción de la tecnología

| Capa | Tecnología |
| --- | --- |
| Backend | Python 3.12, FastAPI, uvicorn; worker de SQS en la misma imagen |
| Frontend | SPA en JavaScript sin framework (`app.js`, `kut.css`, `pages.js`); se publica en S3 y CloudFront la sirve en `/static/*` |
| Datos | DynamoDB (3 tablas), ElastiCache Valkey, SQS con DLQ, Secrets Manager |
| Cómputo | Auto Scaling Group de EC2 t3.small detrás de un Application Load Balancer, en 2 zonas de disponibilidad |
| Borde | Route 53, ACM, CloudFront, AWS WAF |
| Identidad | Amazon Cognito |
| Contenedores | Docker; imagen `ikramzaldivar/kutnz-api` en Docker Hub, con copia en ECR para las instancias |
| Infraestructura como código | Terraform (proveedor AWS); estado en S3 con bloqueo nativo |
| CI/CD | GitHub Actions con Environments `dev`, `prod` e `infra` |
| Pruebas | pytest, moto (DynamoDB y SQS simulados), fakeredis, pytest-cov |
| APM | Sentry (SDK de Python con integración de FastAPI) |
| Métricas y logs | CloudWatch (dashboard, alarmas, logs) y el agente de CloudWatch para la memoria |

### Equivalencias con lo que pide el enunciado

| Enunciado (Azure) | En kut.nz (AWS + GitHub) |
| --- | --- |
| Azure DevOps: tableros | GitHub Projects: Epic → PBI → Historia → Tarea con sub-issues |
| Azure DevOps: Wiki | Wiki de GitHub en `kutnz-backend` |
| Azure Repos y PRs | Repositorios de GitHub con *ruleset* en `main` y pull requests |
| Azure Pipelines (stages y approvals) | GitHub Actions con Environments y *required reviewers* |
| Service connection a Azure | OIDC de GitHub Actions → rol IAM por ambiente, sin llaves guardadas |
| Service connection a Docker Hub | Secrets `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` (token personal) |
| App Service (Dev y Prod) | Dos stacks de AWS: `dev.kut.nz` y `kut.nz` |
| Application Insights (APM) | Sentry: trazas, errores y logs |
| Métricas del App Service Plan | CloudWatch: CPU (EC2), memoria (CWAgent) y requests (ALB) |
| Iconos de Azure | Iconos oficiales de AWS en los diagramas |

## 4. Componentes y métodos

El backend es una aplicación FastAPI organizada en módulos. La única pieza nueva de esta materia es `apm.py`, que inicializa Sentry y envuelve `app.main:app` **sin modificarlo**.

| Componente | Módulo | Métodos principales |
| --- | --- | --- |
| API y redirección | `app/main.py` | `create_link`, `list_links`, `patch_link`, `delete_link`, `link_stats`, `visit`, `preview`, `resolve` |
| Reglas de negocio | `app/links.py` | `create`, `get_owned`, `update`, `delete`, `list_for`, `status_of` |
| Códigos y alias | `app/codes.py` | `generate_code`, `normalize`, `validate_alias` |
| Validación y seguridad | `app/urls.py`, `app/security.py` | `validate_target`, `check_target`, `hash_password` |
| Usuarios | `app/auth.py` | `optional_user`, `require_user`, `require_admin` |
| Caché | `app/cache.py` | `get_link`, `put_link`, `invalidate`, `hit` (rate limiting) |
| Datos | `app/store.py` | `create_link`, `get_link`, `update_link`, `consume_limited_click`, `get_stats` |
| Analítica | `app/clicks.py`, `worker/worker.py` | `build_event`, `publish`, `process` |
| APM (nuevo) | `apm.py` | `init_sentry`, middleware `X-Kut-Version`, rutas de demostración en Dev |

![Diagrama de clases y módulos](diagramas/clases.png)

*Diagrama de clases: entidades (azul marino), capa web (azul), lógica (naranja), datos (verde) y el módulo nuevo de APM (morado).*

## 5. Infraestructura en AWS

![Infraestructura en AWS](diagramas/infraestructura.png)

*Diagrama de infraestructura: Prod (stack existente), Dev (stack nuevo) y los recursos de CI/CD.*

**Flujo de una visita:**

1. Route 53 resuelve el dominio.
2. AWS WAF filtra la petición.
3. CloudFront sirve `/static/*` desde S3 y manda lo demás al ALB.
4. El ALB reparte entre las instancias EC2.
5. La API busca el código en Valkey; si no está, lo lee de DynamoDB.
6. Responde 302 y publica el clic en SQS, de donde lo procesa el worker.

### Recursos creados

Inventario tomado con la CLI de AWS el 17 de noviembre de 2026:

| Recurso | Prod (`kut.nz`) | Dev (`dev.kut.nz`) |
| --- | --- | --- |
| Auto Scaling Group | `kutnz-app`: mínimo 2, máximo 6, 2 instancias t3.small (us-east-1a y 1b) | `kutnz-dev-app`: mínimo 1, máximo 2, 1 instancia t3.small |
| Application Load Balancer | `kutnz-alb` (activo) | `kutnz-dev-alb` (activo) |
| CloudFront + WAF | `E1K0KHM2TBYBNI` → kut.nz | `EYNE8MWJ2JA1O` → dev.kut.nz |
| ElastiCache Valkey | `kutnz-cache`: 2 nodos, Multi-AZ | `kutnz-dev-cache`: 1 nodo |
| DynamoDB | `kutnz-links`, `kutnz-stats`, `kutnz-moderation` | `kutnz-dev-links`, `kutnz-dev-stats`, `kutnz-dev-moderation` |
| SQS | `kutnz-clicks` + DLQ | `kutnz-dev-clicks` + DLQ |
| Cognito | `kutnz-users` | `kutnz-dev-users` |
| ECR | `kutnz` | `kutnz-dev` |
| CloudWatch | Dashboard `kutnz`, 4 alarmas | Dashboard `kutnz-dev` (con CPU y memoria), 4 alarmas |
| Quién lo administra | Terraform del repo `kutnz` (no se modificó) | Terraform del repo `kutnz-infra` |

**Recursos de CI/CD (`kutnz-infra/bootstrap`):**
- el bucket `kutnz-tfstate-595981034933`, con el estado de Terraform;
- los roles `kutnz-gh-dev` y `kutnz-gh-prod` para desplegar;
- los roles `kutnz-gh-infra-plan` (solo lectura) y `kutnz-gh-infra-apply` para Terraform.

## 6. Repositorio de infraestructura (Terraform)

`kutnz-infra` organiza el Terraform original en tres partes:
- `modules/kutnz`: un módulo con un ambiente completo, 74 recursos.
- `envs/dev`: el ambiente Dev, que usa ese módulo con valores más chicos.
- `bootstrap/`: el estado de Terraform y los roles OIDC.

Lo que se agregó al módulo, todo como variables:
- `zone_name`, para crear `dev.kut.nz` dentro de la zona de `kut.nz`;
- `cache_nodes`;
- `memory_metrics`, que instala el agente de CloudWatch;
- `extra_env`;
- las preferencias del instance refresh.

Además, los archivos estáticos ya no los sube Terraform: los publica el pipeline del frontend.

![Repositorio kutnz-infra](capturas/04_repo_infra.png)

*Repositorio `kutnz-infra`: módulo, ambiente Dev y bootstrap.*

El pipeline `terraform.yml` hace lo siguiente:
- **En cada PR:** corre `fmt`, `validate` y checkov, y publica el `terraform plan` como comentario.
- **Al hacer merge:** aplica con la aprobación del environment `infra`.
- **Manualmente** (*Run workflow*): enciende o apaga Dev.

![Plan de Terraform comentado en el PR #21](capturas/09_pr21_terraform_plan.png)

*PR #21 de `kutnz-infra`: el bot publica el resultado del `terraform plan` de Dev.*

## 7. Plan de trabajo (tablero)

El backlog vive en el GitHub Project **kut.nz**. Usamos la jerarquía de Azure Boards con sub-issues de GitHub:
- **Epic** (7);
- **PBI** (17);
- **Historia de usuario** (17, cada una con criterios de aceptación);
- **Tarea** (44).

El Project tiene los campos Status, Sprint (1 a 8), Tipo y Estimación. Los sprints 1 a 6 corresponden a la aplicación construida para Sistemas Escalables; los sprints 7 y 8, a la entrega continua de esta materia. Cada PR se liga a su tarea con `Closes #n` o `Refs #n`, así cada commit queda relacionado con un work item.

![Tablero Kanban del Project kut.nz](capturas/01_tablero_kanban.png)

*Tablero por estado: Backlog, To Do, In Progress, In Review y Done.*

![Epic con sus PBI como sub-issues](capturas/02_epic_subissues.png)

*Epic E4 (pipeline de backend) con sus PBI como sub-issues y el avance de cada uno.*

## 8. Wiki

La Wiki de `kutnz-backend` tiene la propuesta completa en Markdown:
- descripción y componentes con diagrama de clases;
- stack tecnológico;
- recursos con el diagrama de infraestructura;
- diagrama de deployment;
- estrategia de ramas y plan de trabajo.

La barra lateral enlaza los tres repos, el tablero y los dos ambientes.

![Wiki del proyecto](capturas/03_wiki.png)

*Página principal de la Wiki.*

## 9. Estrategia de ramas y pull requests

Usamos **GitHub Flow**:
- cada cambio sale de `main` en una rama `feature/<issue>-<descripcion>`, `fix/<issue>-<descripcion>` o `hotfix/<descripcion>`;
- vuelve a `main` por pull request;
- cada merge a `main` despliega a Dev y espera la aprobación para Prod.

![Estrategia de ramas](diagramas/ramas.png)

*GitHub Flow con los ambientes Dev y Prod.*

La rama `main` de los tres repos está protegida por la *ruleset* "main protegida":
- PR obligatorio con una aprobación;
- los checks de CI deben pasar (Build y UAT en el backend, Build en el frontend, `fmt · validate · checkov` en infra);
- sin force push y sin borrar la rama.

La única excepción es que la administradora del repo puede hacer merge de un PR sin esperar la aprobación, nunca hacer push directo.

![Ruleset de main](capturas/05_ruleset_main.png)

*Ruleset "main protegida", activa sobre la rama por defecto.*

![Reglas de la ruleset](capturas/06_ruleset_reglas.png)

*Reglas activas: PR obligatorio, checks de estado obligatorios y bloqueo de force push.*

![PR #57 de kutnz-backend](capturas/07_pr57.png)

*PR #57 (`fix/37-sentry-sin-ips`): descripción con plantilla, enlace a la tarea y pruebas.*

![Merge bloqueado hasta tener revisión](capturas/08_pr57_merge_bloqueado.png)

*El merge queda bloqueado hasta que alguien con permiso de escritura apruebe; los checks ya pasaron.*

PRs hechos con esta estrategia, todos aprobados por Juan Pablo antes del merge:
- `kutnz-infra#21`: roles OIDC con el claim `sub` inmutable de GitHub;
- `kutnz-backend#56`: el script de deploy ignora los `\r` del `user_data`;
- `kutnz-backend#57`: no mandar a Sentry los logs de acceso, que traen IPs;
- `kutnz-frontend#12`: etiqueta «IDC 2026» junto al logo, el cambio de punta a punta de la sección 11.

## 10. Pipelines

![Pipelines y ambientes](diagramas/deployment.png)

*Diagrama de deployment: pipelines de backend, frontend e infraestructura.*

### Backend (`kutnz-backend/.github/workflows/pipeline.yml`)

1. **Build:** instala las dependencias y construye la imagen Docker. El DSN de Sentry y el commit entran como `build-arg`.
2. **UAT:** `pytest` con reporte JUnit y cobertura. Si la cobertura baja de 80 %, el job falla.
3. **Publicar en Docker Hub:** sube `ikramzaldivar/kutnz-api:sha-<commit>`.
4. **Deploy Dev** (environment `dev`):
   - lee de la plantilla de lanzamiento del ASG qué imagen de ECR descargan las instancias y publica ahí la imagen nueva;
   - lanza un *instance refresh* que crea la instancia nueva antes de quitar la vieja;
   - smoke test: `/healthz` debe responder con la cabecera `X-Kut-Version` del commit.
5. **Deploy Prod** (environment `prod`): espera la aprobación de un revisor y repite el despliegue con **la misma imagen**. Al terminar crea el tag `v1.0.<n>`.

![Corrida del pipeline de backend](capturas/10_pipeline_backend.png)

*Corrida del pipeline: Build, UAT, Docker Hub y Dev en verde. Esta corrida se canceló a propósito antes de Prod porque llevaba los dos errores que corrigen los PR #56 y #57.*

![Resultado de las pruebas y cobertura](capturas/11_pruebas_cobertura.png)

*Resumen del job UAT: cobertura por archivo (83 % en total) y 38 pruebas aprobadas, 0 fallidas.*

![Log del deploy a Dev](capturas/12_deploy_dev_log.png)

*Deploy Dev: la imagen se publica en ECR, el instance refresh avanza de 0 a 100 % y el smoke test confirma la versión `37ba547` en https://dev.kut.nz.*

### Docker Hub

![Imagen en Docker Hub](capturas/16_docker_hub.png)

*Repositorio `ikramzaldivar/kutnz-api` en Docker Hub con la etiqueta `sha-37ba547`.*

### Conexión con AWS (equivalente a la *service connection*)

GitHub Actions no guarda llaves de AWS. Cada job pide a GitHub un token OIDC y lo cambia por credenciales temporales del rol de su ambiente. La política de confianza de cada rol solo acepta tokens:
- del repositorio correcto, identificado por su ID;
- del environment correcto.

![Environment prod](capturas/14_environment_prod.png)

*Environment `prod` de `kutnz-backend`: revisores obligatorios (Ikram, Juan Pablo y Rodrigo) y solo se despliega desde `main`.*

![Variables del environment prod](capturas/15_environment_variables.png)

*Variables del environment: `AWS_ROLE_ARN` (el rol que asume el pipeline), `ASG_NAME` y `PUBLIC_URL`.*

![Política de confianza del rol kutnz-gh-prod](capturas/24_iam_oidc_prod.png)

*Rol IAM `kutnz-gh-prod`: solo lo pueden asumir los jobs del environment `prod` de `kutnz-backend` y `kutnz-frontend`.*

### Frontend (`kutnz-frontend/.github/workflows/pipeline.yml`)

1. **Build:** `node scripts/validate.mjs`. Revisa la sintaxis de cada JS, las llaves de `kut.css`, el `manifest.json` y que existan los archivos que referencia `index.html`.
2. **Deploy Dev:**
   - `aws s3 sync` al bucket de Dev;
   - invalidación de `/static/*` en CloudFront;
   - smoke test que compara el SHA-256 de lo publicado.
3. **Deploy Prod:** el mismo artefacto en Prod, después de la aprobación del environment `prod`.

![Pipeline del frontend esperando la aprobación](capturas/13_frontend_espera_aprobacion.png)

*Pipeline del frontend: Build y Deploy Dev en verde. Deploy Prod espera la revisión ("Review deployments").*

## 11. Ambientes Dev y Prod

| | Dev | Prod |
| --- | --- | --- |
| URL | https://dev.kut.nz | https://kut.nz |
| Despliegue | Automático con cada merge a `main` | Después de Dev, con aprobación |
| Tamaño | 1–2 instancias, Valkey de 1 nodo | 2–6 instancias, Valkey Multi-AZ |
| APM | Sentry, environment `dev` (100 % de trazas) | Sentry, environment `prod` (20 % de trazas) |
| Extras | Agente de CloudWatch (memoria), rutas `/_apm/*` de demostración | — |
| Costo encendido | ≈ 0.10 USD/h | ≈ 0.16 USD/h |

![kut.nz en Dev](capturas/17_dev_kut_nz.png)

*https://dev.kut.nz, publicado por los pipelines de backend y frontend.*

![kut.nz en Prod](capturas/18_prod_kut_nz.png)

*https://kut.nz (Prod), con una sesión de administrador iniciada.*

### Un cambio de Dev a Prod (PR `kutnz-frontend#12`)

Para probar el flujo completo se agregó una etiqueta amarilla «IDC 2026» junto al logo (`static/kut.css`), con la tarea `kutnz-frontend#11`:

1. Rama `feature/11-etiqueta-idc` y PR #12 con `Closes #11`. El CI validó el frontend.
2. Juan Pablo aprobó el PR y se hizo merge a `main`.
3. El pipeline publicó el cambio en Dev **sin aprobación**. En ese momento Prod seguía sin la etiqueta.

![El cambio ya se ve en Dev](capturas/25_cambio_dev_idc.png)

*https://dev.kut.nz con la etiqueta «IDC 2026» después del merge.*

![Prod antes de aprobar](capturas/26_prod_antes_aprobacion.png)

*https://kut.nz al mismo tiempo: Prod no cambia hasta que alguien aprueba.*

4. Se aprobó el environment `prod` ("Review deployments" → Approve) y el mismo artefacto se publicó en Prod.

![Pipeline aprobado](capturas/28_pipeline_front_aprobado.png)

*Corrida del pipeline después de la aprobación: Build, Deploy Dev y Deploy Prod en verde.*

![El cambio ya se ve en Prod](capturas/27_cambio_prod_idc.png)

*https://kut.nz con la etiqueta después de aprobar.*

En el backend se siguió el mismo camino con los PR #56 y #57: después de aprobar Prod, `https://kut.nz/healthz` responde `X-Kut-Version: f63dfa8`, el mismo commit que pasó por Dev.

## 12. APM con Sentry

`apm.py` inicializa Sentry antes de crear la app, con las integraciones de FastAPI, Starlette, Redis, httpx y boto3. El ambiente sale de `KUT_PUBLIC_HOST` y la versión del commit. Para no mandar datos personales:
- `send_default_pii=False`;
- se ignora el logger de acceso de uvicorn, porque trae la IP del visitante (PR #57).

En Dev, `KUT_APM_DEMO=1` agrega dos rutas:
- `/_apm/error` genera una excepción;
- `/_apm/message` manda un mensaje.

![Issues en Sentry](capturas/19_sentry_issues.png)

*Issues: el error de demostración (KUTNZ-BACKEND-2) y el mensaje (KUTNZ-BACKEND-1), ambos del environment `dev` y la versión `37ba547`.*

![Detalle del error con stack trace](capturas/20_sentry_error.png)

*Detalle del error: excepción no controlada capturada por Starlette, con la URL, la traza asociada y el stack trace hasta `apm.py`.*

![Traza de una redirección](capturas/21_sentry_traza.png)

*Traza de una redirección (`/{raw_code}`) en Dev:*
1. *fallo de caché en Valkey (`GET`);*
2. *lectura en DynamoDB (`GetItem`);*
3. *escritura en caché (`SET`).*

*Total: 48.8 ms.*

![Mensajes en Sentry Logs](capturas/22_sentry_logs.png)

*Sentry Logs: el mensaje de demostración enviado desde Dev.*

## 13. Métricas en CloudWatch

El dashboard `kutnz-dev` muestra:
- peticiones por minuto y latencia p50/p95/p99 del ALB;
- instancias en servicio, respuestas por código, DynamoDB y la cola de clics;
- **CPU** de las instancias (`AWS/EC2 CPUUtilization`);
- **memoria** usada (`CWAgent mem_used_percent`, del agente de CloudWatch instalado por Terraform).

El pico de requests de las 10:23 es el tráfico que generamos para esta captura.

![Dashboard de CloudWatch de Dev](capturas/23_cloudwatch_dashboard.png)

*Dashboard `kutnz-dev`: requests (arriba a la izquierda), CPU (abajo a la izquierda) y memoria (abajo a la derecha), alrededor de 28 % de uso.*

Notas:
- El widget de caché no muestra datos en Dev: con un solo nodo, Valkey publica la métrica por nodo y no por grupo de replicación.
- En Prod no se instaló el agente de memoria, para no modificar su infraestructura. Su CPU y sus requests se ven en el dashboard `kutnz` y en la consola de EC2.

## 14. Problemas que encontramos y cómo los resolvimos

| Problema | Causa | Solución |
| --- | --- | --- |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` en el primer deploy | GitHub firma el claim `sub` con el formato inmutable `repo:usuario@id/repo@id:...` | Se actualizaron las políticas de confianza de los roles (PR `kutnz-infra#21`) |
| El plan del PR se quedaba en `pending` | Compartía el grupo de concurrencia con un apply que esperaba aprobación | Cada PR tiene su propio grupo de concurrencia |
| `Password required` al publicar en Docker Hub (primera corrida del backend) | Todavía no existía el secret `DOCKERHUB_TOKEN` en el repo | Se creó un token de acceso de Docker Hub con permisos de lectura y escritura y se guardó como secret del repo |
| `invalid reference format ... kutnz-dev:latest\r` | La plantilla de lanzamiento se generó desde Windows con CRLF | Se normalizó el `user_data` de Dev a LF, el script ignora `\r` (PR `kutnz-backend#56`) y los repos usan `core.autocrlf=false` |
| Sentry recibía IPs en los logs | El logger `uvicorn.access` incluye la IP del visitante | `ignore_logger("uvicorn.access")` con su prueba (PR `kutnz-backend#57`) |
| `InvalidLaunchTemplateId.Malformed: Malformed launch template Id: None` en *Deploy Dev* | Se hizo merge a `main` con Dev apagado: no existe el ASG del que se lee la plantilla | Encender Dev (`apply` en `kutnz-infra`) y volver a correr el job fallido (*Re-run failed jobs*) |
| `InvalidClientTokenId` al usar Terraform o la AWS CLI desde una máquina local | La llave de acceso local ya no era válida | Los pipelines no dependen de ella (usan OIDC). Para trabajar en local, se vuelve a configurar el perfil `kutnz` |

## 15. Cumplimiento de la rúbrica

| Criterio | Evidencia | Estado |
| --- | --- | --- |
| Documentación de la propuesta en Wiki | Sección 8 | Cumplido |
| Plan de trabajo: PBI, historias y tareas | Sección 7 | Cumplido |
| Ambientes Dev y Prod para backend y frontend | Secciones 10 y 11 | Cumplido |
| Estrategia de ramas (ramas y PR, sin commits directos a `main`) | Sección 9 | Cumplido |
| Pipeline de backend con UAT y cobertura | Sección 10 | Cumplido |
| Pipeline de frontend en ambos ambientes | Sección 10 | Cumplido |
| Se ve el cambio en Dev | Sección 11 (PR #12) | Cumplido |
| Aprobación hacia Prod | Secciones 10 y 11 | Cumplido |
| Se ve el cambio en Prod | Sección 11 (PR #12) | Cumplido |
| Monitoreo APM: trazas, errores y mensajes | Sección 12 | Cumplido |
| Métricas: CPU, memoria y requests | Sección 13 | Cumplido |
| Repo de infraestructura con Terraform | Sección 6 | Cumplido |

## 16. Guion de la demo

1. Explicar el proyecto y la tecnología con los diagramas de la Wiki (secciones 2 a 5).
2. Mostrar el tablero y la estrategia de ramas (secciones 7 y 9).
3. En `kutnz-frontend`, crear la rama `feature/10-cambio-demo`, hacer un cambio visible en `app.js` o `kut.css` y abrir el PR con `Closes #10`. El CI corre la validación.
4. Otro integrante **aprueba el PR** y se hace merge.
5. El pipeline despliega a **Dev**. Mostrar las pruebas unitarias del backend (sección 10) y abrir https://dev.kut.nz para ver el cambio. Así se vio en el ensayo: sección 11.
6. **Aprobar Prod** ("Review deployments" → Approve) y abrir https://kut.nz para ver el cambio en producción. Así se vio en el ensayo: sección 11.
7. En Sentry, mostrar una traza, un error y un mensaje: abrir `/_apm/error` y `/_apm/message` en Dev (sección 12).
8. En CloudWatch, mostrar CPU, memoria y requests (sección 13).

## 17. Antes y después de la presentación

- Dev se apagó al terminar el ensayo para no generar costo.
- Antes de la demo, encender Dev (*Run workflow* → `apply` en `kutnz-infra`) y Prod (`deploy.sh` del repo `kutnz`). Después, apagarlos para no generar costo.
