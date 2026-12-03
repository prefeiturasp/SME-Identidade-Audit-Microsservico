# Autenticação no Keycloak

Definida em `apps/eventos/clientes/keycloak_admin.py`. A leitura da Admin REST
API do Keycloak utiliza uma Service Account dedicada ao MS-Auditoria,
autenticada pelo fluxo `client_credentials` no realm configurado em
`KEYCLOAK_REALM`.

A autenticação das requisições recebidas pela API do microsserviço é tratada
por `AutenticacaoApiKey`, independentemente da credencial administrativa
utilizada nas consultas ao Keycloak.

---

## Client de serviço

| Configuração | Valor |
|---|---|
| Client ID | (identificador de referência, configurável por ambiente) |
| Realm | `KEYCLOAK_REALM` (`COTIC` por padrão) |
| Client type | OpenID Connect |
| Client authentication | ON |
| Service accounts roles | ON |
| Standard flow | OFF |
| Direct access grants | OFF |
| Implicit flow | OFF |
| Authorization | OFF |

A Service Account possui somente permissões de leitura. As roles são
atribuídas no client `realm-management` do realm monitorado e disponibilizadas
nos Role Scope Mappings do client dedicado.

---

## Fluxo de autenticação

`obter_token_acesso()` solicita um token por meio de
`POST /realms/{realm}/protocol/openid-connect/token`, enviando o client ID,
o client secret e `grant_type=client_credentials`.

As consultas administrativas enviam o token no header
`Authorization: Bearer <access_token>`. Cada consulta do cliente HTTP obtém
um token pelo método centralizado. Falhas HTTP de comunicação, respostas de
autenticação diferentes de `200` ou ausência de `access_token` são tratadas
por `KeycloakAdminError`.

---

## Permissões administrativas

Todas as roles pertencem ao client `realm-management` do realm configurado.

| Processo | Método | Endpoint da Admin REST API | Role |
|---|---|---|---|
| Consulta de eventos de usuário | `consultar_eventos()` | `GET /admin/realms/{realm}/events` | `view-events` |
| Consulta de eventos administrativos | `consultar_admin_events()` | `GET /admin/realms/{realm}/admin-events` | `view-events` |
| Consulta dos dados e identificadores de usuários | `consultar_usuario()` | `GET /admin/realms/{realm}/users/{usuario_id}` | `view-users` |

Não são necessárias permissões de escrita, gerenciamento de eventos ou
consulta de clients. O identificador do client executor é obtido do próprio
evento, sem uma consulta complementar de clients.

---

## Configuração

| Variável | Papel |
|---|---|
| `KEYCLOAK_URL_SERVIDOR` | URL base do Keycloak |
| `KEYCLOAK_REALM` | Realm de autenticação e destino da captura periódica (`COTIC` por padrão) |
| `KEYCLOAK_AUDITORIA_CLIENT_ID` | Identificador do client dedicado |
| `KEYCLOAK_AUDITORIA_CLIENT_SECRET` | Credencial confidencial do client |
| `KEYCLOAK_VERIFICAR_SSL` | Verificação do certificado TLS (padrão `true`) |
| `KEYCLOAK_TIMEOUT` | Tempo limite das requisições, em segundos (padrão `30`) |

As credenciais devem estar disponíveis nos processos da API e nos workers
responsáveis pela captura, sem inclusão de secrets na documentação ou no
repositório.