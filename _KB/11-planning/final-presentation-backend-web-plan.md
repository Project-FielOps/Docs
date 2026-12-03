# Plano de correção e validação da apresentação final

**Escopo:** backend/API e interface administrativa Web do FieldOps.

**Fora do escopo desta rodada:** geração do APK, instalação Android, câmera do mobile, operação offline no dispositivo e sincronização executada pelo aplicativo mobile.

**Roteiro oficial:** os 12 critérios da ficha `FieldOps_2026.xlsx`.

**Ambiente de apresentação aprovado para esta rodada:** EC2 com Docker Compose, API Spring Boot, PostgreSQL em container e frontend Angular servido por Nginx. RDS, S3, ALB, CloudFront e HTTPS não são dependências deste roteiro acadêmico.

## Decisões de implementação

1. O PostgreSQL em container será a fonte persistente do ambiente EC2.
2. O banco não será editado manualmente para fabricar resultados.
3. Clientes, locais, equipamentos, modelos e inspeções serão criados pelo Web ou por endpoints autorizados de preparação de cenário.
4. O campo `equipment.qr_code` continuará sendo a fonte do código do equipamento.
5. Se o cadastro de equipamento não informar um QR Code, a API gerará um código único com o formato `EQ-XXXXXXXXXXXX` e o salvará no PostgreSQL.
6. A imagem do QR Code será gerada na interface a partir do texto retornado pela API. Não haverá arquivo de QR no S3.
7. O mobile, quando usado futuramente, continuará consultando `GET /api/v1/equipment/by-qr/{qrCode}`.
8. O texto do QR não será alterado automaticamente em edição. Se o campo ficar vazio durante a edição, o valor persistido será preservado.

## Estado inicial e riscos conhecidos

- O backend já possui CRUD de clientes, locais e equipamentos.
- O backend já possui unicidade de `qr_code` no banco.
- O Web já lista equipamento e pesquisa por QR textual.
- O Web ainda não gerava automaticamente o QR nem mostrava sua imagem.
- O formulário exigia QR informado manualmente.
- A integração Playwright existente já utiliza API real em vários fluxos, mas ainda não cobria criação de equipamento pela tela, persistência do QR e visualização da imagem.
- Os repositórios possuem alterações locais preexistentes em workflows e configuração de CORS. Elas devem ser preservadas e separadas dos commits desta tarefa.

## Fases e tasks

### Fase 0 — Baseline e ambiente

#### F0-T01 — Confirmar repositórios e alterações locais

- Registrar branch e commit de `API/`.
- Registrar branch e commit de `interface-administrativa/`.
- Não incluir alterações preexistentes em commits da tarefa.
- Confirmar Java 21, Maven, Node, npm, Docker e Docker Compose.

**Saída:** baseline reproduzível e lista de alterações alheias preservadas.

#### F0-T02 — Confirmar ambiente EC2

- Confirmar API e PostgreSQL no Compose.
- Confirmar frontend no Nginx.
- Confirmar persistência dos volumes Docker.
- Confirmar que a porta do PostgreSQL não está pública.
- Confirmar `GET /actuator/health`.

**Aceite:** reiniciar containers não perde registros criados pela Web.

### Fase 1 — QR Code no backend

#### BE-T01 — QR opcional na criação

Alterar `EquipmentUpsertRequest` para aceitar QR vazio na criação, mantendo limite de 255 caracteres.

#### BE-T02 — Geração única no serviço

Em `EquipmentService`:

- normalizar QR informado com `trim`;
- gerar `EQ-XXXXXXXXXXXX` quando ausente;
- verificar colisão antes de persistir;
- preservar QR existente na edição quando o campo vier vazio;
- rejeitar QR explícito duplicado com HTTP 409.

#### BE-T03 — Persistência e consulta

Validar o caminho:

```text
POST /api/v1/sites/{siteId}/equipment
  → PostgreSQL.equipment.qr_code
  → GET /api/v1/equipment/by-qr/{qrCode}
```

#### BE-T04 — Testes de integração

Cobrir:

- criação sem QR;
- geração no formato esperado;
- persistência;
- consulta pelo QR retornado;
- edição sem QR preservando o valor;
- QR explícito duplicado;
- acesso sem autorização adequada;
- equipamento e QR vinculados ao local correto.

### Fase 2 — Visualização do QR no Web

#### WEB-T01 — Dependência de geração visual

Adicionar a biblioteca `qrcode` e seus tipos ao frontend.

O valor persistido continuará sendo texto no banco. A dependência apenas transforma o texto em imagem no navegador.

#### WEB-T02 — Formulário de equipamento

- Tornar o campo QR opcional na criação.
- Exibir a mensagem `Gerado automaticamente se ficar vazio`.
- Manter o QR existente na edição.
- Exibir erro de duplicidade retornado pela API.

#### WEB-T03 — Dialog de visualização

Criar um diálogo acessível que apresente:

- nome do equipamento;
- patrimônio;
- código textual;
- imagem QR;
- texto alternativo da imagem;
- ação de fechar.

#### WEB-T04 — Lista de equipamentos

- Adicionar ação `Visualizar QR Code` por equipamento.
- Manter a coluna textual `Código QR`.
- Manter pesquisa por QR.
- Permitir abrir o QR sem alterar o equipamento.

#### WEB-T05 — Estados de interface

Cobrir:

- QR vazio antes do salvamento;
- QR gerado após resposta 201;
- QR existente na edição;
- erro 409;
- equipamento sem resultado;
- falha da API;
- diálogo com imagem carregada;
- texto alternativo e foco de teclado.

### Fase 3 — Playwright contra API real

#### E2E-T01 — Criação Web de equipamento

O teste deve:

1. autenticar como ADMIN;
2. abrir `/app/equipment`;
3. selecionar cliente;
4. selecionar local;
5. abrir `Novo equipamento`;
6. informar nome e patrimônio;
7. deixar QR vazio;
8. salvar pela tela;
9. verificar mensagem de sucesso;
10. verificar o QR gerado na tabela;
11. consultar o equipamento pela pesquisa QR;
12. recarregar a página;
13. confirmar que o QR permanece igual;
14. abrir `Visualizar QR Code`;
15. confirmar a imagem e o texto exibido.

O teste não poderá interceptar as requisições do fluxo principal.

#### E2E-T02 — QR explícito e consulta

O teste deve:

- criar equipamento com QR explícito;
- confirmar que o valor exibido é exatamente o enviado;
- pesquisar por esse QR;
- confirmar nome, local e status.

#### E2E-T03 — QR duplicado

O teste deve:

- tentar criar outro equipamento com QR já usado;
- confirmar HTTP 409;
- confirmar mensagem de conflito na tela;
- confirmar que o formulário permanece aberto;
- confirmar que nenhum segundo equipamento foi criado.

#### E2E-T04 — Persistência após reload

O teste deve validar:

- registro visível antes do reload;
- registro visível depois do reload;
- mesmo QR antes e depois;
- consulta direta pelo endpoint usando o valor salvo.

#### E2E-T05 — Jornada Web/API dos critérios 01, 03, 04, 05, 06 e 11

Executar pelo navegador, com API real:

- login ADMIN;
- criação de cliente, local e equipamento;
- criação e publicação de modelo;
- criação e atribuição de inspeção;
- login SUPERVISOR;
- abertura da revisão;
- aprovação ou reprovação com motivo;
- confirmação dos estados na API após cada operação.

### Fase 4 — Testes automatizados e qualidade

#### QA-T01 — Backend

Executar:

```bash
cd API
mvn clean test
mvn clean package
```

#### QA-T02 — Web unit/integration

Executar:

```bash
cd interface-administrativa
npm test -- --watch=false
npm run build
npx prettier --check src
```

#### QA-T03 — Playwright real

Com API e banco ativos:

```bash
cd interface-administrativa
FIELDOPS_E2E_PASSWORD='<senha-do-ambiente>' npm run e2e -- --project=chromium-desktop
```

Para validar responsividade:

```bash
FIELDOPS_E2E_PASSWORD='<senha-do-ambiente>' npm run e2e -- --project=chromium-mobile
```

#### QA-T04 — Verificação de contrato

Confirmar no navegador e nos logs sanitizados:

- nenhum request para `localhost` em produção;
- nenhum segredo no bundle;
- requests usam `/api/v1`;
- 401 dispara fluxo de sessão;
- 403 preserva a página;
- 404 e 409 exibem erro específico;
- POST de equipamento retorna `qrCode`;
- GET por QR retorna o mesmo equipamento.

#### QA-T05 — Verificação de acessibilidade

Usar Playwright/Axe nas telas:

- login;
- lista de equipamentos;
- formulário de equipamento;
- diálogo do QR;
- lista de inspeções;
- revisão.

Validar também:

- foco inicial;
- foco preso no diálogo;
- fechamento por teclado;
- texto alternativo da imagem;
- labels visíveis;
- mensagens de erro associadas aos campos.

### Fase 5 — Ensaio final dos 12 critérios

O plano mobile complementar está em [final-presentation-mobile-plan.md](final-presentation-mobile-plan.md). Os critérios mobile só podem ser marcados como aprovados após instalação e execução no APK; exportação Expo e código compilável não substituem essa evidência.

Critérios Backend/Web a validar:

| Critério | Escopo nesta rodada | Evidência |
|---|---|---|
| 01 AWS frontend/API/banco | Sim | URL EC2, health, criação e reload |
| 02 APK instalado | Em validação | Build EAS Android em processamento; instalação ainda depende do artefato |
| 03 Login autorizado | Sim | Playwright real ADMIN/SUPERVISOR |
| 04 Cadastros persistentes | Sim | Playwright cria e recarrega |
| 05 Modelo publicado | Sim | Playwright Web/API |
| 06 Agendamento/atribuição | Sim | Playwright Web/API |
| 07 QR no APK | Pendente de runtime | Scanner e fallback manual implementados; falta validar no APK |
| 08 Checklist/NC/foto | Parcial Web/API + mobile compilável | Contrato e fila implementados; falta execução no APK |
| 09 Offline-first | Pendente de runtime | Cache, fila e reidratação implementados; falta fechar/reabrir no Android |
| 10 Reconexão/sync | Pendente de runtime | Push idempotente e retry implementados; falta validar com rede alternada |
| 11 Revisão Web | Sim | Playwright SUPERVISOR |
| 12 Estado no APK | Pendente de runtime | Depende de APK instalado e execução Android |

## Critérios finais de conclusão

A rodada Backend/Web só será considerada concluída quando:

- todos os testes backend passarem;
- build Web passar;
- Playwright real passar sem mocks nos cenários principais;
- equipamento puder ser criado sem QR informado;
- API gerar QR único;
- QR ficar persistido no PostgreSQL;
- Web exibir a imagem QR;
- pesquisa por QR localizar o equipamento;
- reload preservar o QR;
- QR duplicado retornar conflito;
- cliente, local e equipamento persistirem;
- modelo puder ser publicado;
- inspeção puder ser atribuída;
- revisão puder ser concluída;
- EC2 reiniciar sem perder dados;
- mobile ter APK instalado e evidência executável dos fluxos offline antes de declarar sucesso;
- documentação e matriz de evidências forem atualizadas.

## Riscos residuais

- EC2 com PostgreSQL em container não oferece as garantias operacionais de RDS.
- Sem S3, evidências de arquivo dependem do volume persistente da EC2.
- Sem APK, os critérios de câmera, offline e sincronização não podem ser aceitos.
- O QR gerado pelo backend é texto persistido; a imagem é uma representação derivada no Web.
- A execução contra AWS exige senha E2E fornecida fora do repositório.

## Registro de execução — 02/12/2026

### Implementações concluídas

- API: `qrCode` passou a ser opcional na criação; quando omitido, o backend gera um identificador único no formato `EQ-XXXXXXXXXXXX`.
- API: QR explícito duplicado retorna conflito; atualização sem QR preserva o valor já salvo.
- Web: formulário informa a geração automática e permite criar equipamento sem preencher QR.
- Web: lista oferece ação para visualizar o QR como imagem, com texto alternativo acessível.
- Web: busca por QR foi validada antes e depois de recarregar a página.
- E2E: foi adicionado fluxo Playwright que cria o equipamento pela tela, consulta o retorno real da API, verifica persistência e testa duplicidade.

### Validações executadas

| Validação | Resultado | Observação |
|---|---:|---|
| Teste backend específico de equipamento/QR | PASS | Criação, geração, persistência, atualização e conflito; Testcontainers/PostgreSQL |
| Suíte backend completa | PASS | Executada com Java 21, conforme requisito do projeto |
| Testes unitários/integrados Web | PASS | 18 arquivos, 39 testes |
| Build de produção Web | PASS | `npm run build`; permanece apenas aviso de CommonJS da biblioteca `qrcode` |
| Prettier Web | PASS | `npx prettier --check src e2e` |
| Playwright QR | PASS | 2/2 testes no Chromium desktop |
| Playwright Web completo | PASS | 22/22 testes no Chromium desktop |
| Persistência real | PASS | QR retornado pelo POST foi conferido no GET e após reload da tela |

### Observação de ambiente

Uma primeira execução E2E usou um container API antigo e falhou porque ainda exigia QR obrigatório. O serviço foi reconstruído com o código atual, mantendo o volume PostgreSQL, e a execução foi repetida com sucesso. Uma execução intermediária do Maven com Java 25 apresentou seis erros de Mockito inline em testes de S3; a repetição com Java 21 passou integralmente.

### Estado da entrega

O plano e as implementações Backend/Web estão prontos para validação independente. APK, câmera,
offline-first e sincronização estão documentados no plano mobile complementar, mas não devem ser
marcados como demonstrados nos critérios oficiais enquanto não houver APK instalado e execução
Android observável.

## Registro pós-publicação — 03/12/2026

- API CI do commit `ade83d4`: **PASS** — [workflow 47025419661](https://github.com/Project-FielOps/API/actions/runs/47025419661).
- CI Web do commit `67d9e97`: **PASS** — [workflow 47025419296](https://github.com/Project-FielOps/interface-administrativa/actions/runs/47025419296).
- Deploy da API e deploy Web: **BLOQUEADOS por SSH**, ambos com `dial tcp ...:22: i/o timeout` — [API](https://github.com/Project-FielOps/API/actions/runs/47025419664) e [Web](https://github.com/Project-FielOps/interface-administrativa/actions/runs/47025419260).
- O bloqueio é de acesso à EC2/security group/rota, portanto não foi declarado que a produção foi atualizada.
