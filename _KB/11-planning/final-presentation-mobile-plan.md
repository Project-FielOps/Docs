# Plano de fechamento — Mobile, APK e offline-first

## Objetivo

Fechar os critérios oficiais da apresentação que dependem do Android: APK instalável, login do
técnico, leitura/consulta do QR Code, execução do checklist, evidência, não conformidade,
persistência local após fechamento e sincronização sem duplicação.

## Fases e tasks

### F6 — Contrato mobile/API

- `MOB-T01`: usar `POST /api/v1/mobile/sync/push` para respostas, início, NC e submissão.
- `MOB-T02`: gerar e persistir `deviceId` no aparelho.
- `MOB-T03`: gerar `operationId` por operação e reenviar com idempotência.
- `MOB-T04`: usar `operationId` e `inspectionItemId` no upload de evidência.

### F7 — Offline-first real

- `MOB-T05`: reidratar respostas pendentes no checklist depois de fechar e reabrir o app.
- `MOB-T06`: manter falhas permanentes e conflitos na fila, sem descarte silencioso.
- `MOB-T07`: permitir retry explícito de operação com erro/conflito.
- `MOB-T08`: sincronizar automaticamente ao recuperar conectividade, preservando a ordem.

### F8 — APK e permissões

- `MOB-T09`: configurar projeto EAS e perfil interno Android com artefato `.apk`.
- `MOB-T10`: manter câmera, QR e localização com mensagens de permissão e alternativa manual.
- `MOB-T11`: apontar o APK para a API publicada via `EXPO_PUBLIC_API_URL`/configuração de ambiente,
  sem `localhost` no build de apresentação.

### F9 — Validação dirigida

- `MOB-T12`: instalar o APK em Android 10/API 29 ou superior.
- `MOB-T13`: executar login como técnico e confirmar somente inspeções atribuídas.
- `MOB-T14`: verificar QR correto, QR divergente e fallback de digitação.
- `MOB-T15`: responder checklist online e offline.
- `MOB-T16`: fechar/reabrir o app offline e confirmar respostas/fotos preservadas.
- `MOB-T17`: reconectar, sincronizar, conferir `SUBMITTED` no backend e ausência de duplicação.
- `MOB-T18`: concluir revisão/aprovação na Web e conferir somente leitura no mobile.

## Critérios de aceite

- O arquivo apresentado é um APK autônomo, sem Expo Go, Metro ou servidor local.
- O aplicativo abre, autentica contra a API publicada e não usa `localhost` no ambiente final.
- O técnico vê apenas sua carteira.
- O QR correto libera a inspeção; QR divergente não confirma o ativo.
- Respostas e fotos são salvas localmente antes da rede e sobrevivem ao fechamento/reabertura.
- O estado oficial da inspeção permanece separado do `syncStatus` local.
- Reenvio do mesmo `operationId` não duplica resposta, NC ou evidência.
- Conflitos e falhas permanecem visíveis e não descartam alteração local.
- Após sincronização, a Web consulta os dados persistidos no PostgreSQL.

## Evidência de código e automação

- `mobile/src/offline/session.ts` e `mobile/src/offline/SyncContext.tsx`: identidade persistente do aparelho.
- `mobile/src/offline/queue.ts`: fila persistente, status `pending/error/conflict` e retry.
- `mobile/src/offline/SyncContext.tsx`: push idempotente para o contrato `/mobile/sync`.
- `mobile/src/api/endpoints.ts`: contrato de sync e upload idempotente de evidência.
- `mobile/app/inspection/[id]/checklist.tsx`: reidratação das respostas pendentes.
- `mobile/eas.json`: perfil `preview` em formato APK.

## Estado de validação

| Item | Resultado |
|---|---|
| TypeScript | PASS |
| Export Android Expo | PASS; bundle gerado, não substitui APK |
| Contrato backend de sync | PASS na suíte Java 21 do backend |
| Build EAS APK | Em processamento no EAS; build anterior falhou por incompatibilidade Worklets |
| Instalação em dispositivo/emulador | Pendente até haver Android conectado ou APK baixado |
| Offline/reabertura/sync em runtime Android | Pendente de execução no APK |

## Riscos honestos

Exportar `dist` ou abrir no Expo Go não atende ao teste do professor. A validação de offline exige
um APK instalado e uma inspeção preparada para o técnico; código compilado sozinho não comprova
persistência em runtime, câmera ou reconexão.

## Registro de execução — 03/12/2026

- `npm run typecheck`: PASS.
- `EXPO_NO_TELEMETRY=1 npx expo export --platform android`: PASS.
- O primeiro build EAS falhou no Gradle porque `expo-modules-core@57.0.14` compilou contra
  `react-native-worklets@0.12.2`; as dependências foram alinhadas pelo Expo SDK 57 para
  `react-native-reanimated@4.5.1` e `react-native-worklets@0.10.1`.
- O perfil EAS `preview` está configurado como APK interno e recebe
  `EXPO_PUBLIC_API_URL=http://3.215.97.96:8080/api/v1`, conforme a configuração publicada do
  aplicativo. A URL precisa ser atualizada se a EC2 de produção for substituída.
- A nova build, ID `a47a34bc-eada-4547-a5b1-793ce426d44c`, foi enviada ao EAS e permanece em
  processamento.
- As APIs públicas observadas (`3.215.97.96` e `54.157.233.233`) não responderam em HTTP e SSH
  na porta 22 expirou. O
  console AWS/CLI também negou `ec2:DescribeInstances` e `ssm:StartSession`; portanto, produção e
  execução no dispositivo ainda não podem ser declaradas concluídas até liberar as portas/regras.

- A build EAS `a47a34bc-eada-4547-a5b1-793ce426d44c` ainda estava `IN_PROGRESS` na última consulta;
  enquanto não houver artefato baixável, não há evidência de APK instalado.
