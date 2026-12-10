# Lorde Agent — versões de teste e cobertura por plataforma

**Revisado em 10/12/2026.** Esta página lista somente arquivos que estão
efetivamente disponíveis para baixar sem login. Novidades ainda em branch
de desenvolvimento não são anunciadas como funcionalidades do instalador.

## Disponibilidade do instalador para o Lorde Hub

### Windows

- **[Baixar Lorde Agent 0.4.0 para Windows](https://github.com/pedrosamuelfeijao/public-donwloads/releases/download/hub-preview-v0.4.0/LordeAgentSetup-0.4.0.exe)**
  (canal de teste, SHA-256 `0e74677f63b31a664a5246895729c0c7cdaaefd63cc1c4707ac55c8400caad6d`).
- Usa o domínio `lordehub.com` e migra as configurações antigas.
- As versões 0.4.0rc23 e 0.3.7 apontam para o domínio antigo e **não devem ser instaladas**.
  Quem tem uma delas deve instalar a 0.4.0 por cima.

### macOS Intel (x86_64) e Apple Silicon (arm64)

- **Versão completa com integração renovada: indisponível para download
  público neste momento.** Não apresentar os ZIPs antigos do Mac Lite
  como equivalentes ao Agent completo.
- Em desenvolvimento e homologação: pareamento com o Hub,
  coleta USB, leitura profunda, catálogo de modelos, ilustrações e Panic Full.
- Ainda é necessário construir, validar e publicar os pacotes por arquitetura.
  A tentativa de upload pelo GitHub Actions falhou por cota de armazenamento.
- **Não** exigir que o técnico desative proteções do macOS para instalar
  aplicativo não assinado. A assinatura/notarização Apple está pendente.

## Matriz de funções

| Função | Windows 0.4.0rc23 público | Windows com alterações pendentes | Mac Intel/Apple Silicon em desenvolvimento |
| --- | --- | --- | --- |
| Leitura USB de iPhone e iPad | Presente; validar em bancada | Reutilizada | Integrada ao código, sem aceite físico final |
| Coleta técnica: serial, IMEI, bateria, armazenamento, cor | Presente quando iOS permite | Mantida | Integrada ao código, sem aceite físico final |
| Catálogo de 178 identificadores Apple | Não incluído nessa release | Implementado em branch | Implementado em branch |
| 33 ilustrações padronizadas | Não incluídas nessa release | Implementadas em branch | Implementadas em branch |
| Pareamento por código com o Hub | Presente | Mantido | Implementado no código; validar com Hub real |
| Envio de eventos e heartbeat | Presente | Mantido | Implementado no código; validar com Hub real |
| Panic Full local | Presente | Mantido | Previsto no código; validar USB em Mac real |
| Resumo Panic Full na verificação do Hub | Depende de contrato/aceite do Hub | Fluxo precisa de teste fim a fim | Envio automático de resumo ainda pendente |
| Autoatualização segura, instalada automaticamente | Mecanismo assinado exige chave de confiança | Pendente de ativação e testes | Ainda não implementada |
| Downloads públicos do novo instalador | Disponível apenas a versão anterior | Novo build pendente | Novos builds pendentes |
| Impressão/rastreamento/WhatsApp | Recursos específicos podem existir | Mantidos no Windows | Não fazem parte do escopo solicitado |

**Atenção:** dados técnicos não garantem leitura completa em todos os iOS.
O Agent deve expor dados indisponíveis sem inventá-los.

## Roteiro de feedback de bancada

1. Identificar versão e arquitetura do sistema.
2. Parear pelo código do Lorde Hub; verificar se o computador aparece online.
3. Conectar iPhone por USB, permitir confiança e conferir nome do modelo,
   serial, armazenamento, bateria e cor (quando disponibilizados pelo iOS).
4. Verificar a ilustração correspondente **quando o novo build estiver publicado**.
5. Testar coleta Panic Full e conferir se o resumo aparece em Verificação
   **apenas após a integração ser concluída**.
6. Desconectar/reconectar USB e internet, testar fila e reiniciar o aplicativo.
7. Registrar prints, versão, modelo iPhone/ProductType, iOS e mensagens de erro.
   Ocultar seriais, IMEIs e dados pessoais nas evidências compartilhadas.

Esta página não cria release nem ativa atualização automática.
