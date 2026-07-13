# ARCHITECTURE.md

Este documento descreve a arquitetura de alto nivel do produto. Ele existe para responder duas perguntas:

1. Onde fica a parte que faz X?
2. O que essa parte faz dentro do sistema?

Este arquivo deve continuar curto. Ele nao tenta explicar cada detalhe de implementacao. A ideia aqui e dar um mapa mental do sistema, nao um manual completo de cada modulo.

## Visao Geral

KipperDev transforma cursos gratuitos do YouTube em certificados verificaveis pagos. O fluxo principal do produto e:

1. O time cadastra ou cura um curso.
2. O aluno consome o conteudo fora da plataforma, no YouTube.
3. A plataforma vende creditos para tentativas de prova.
4. O aluno usa creditos para realizar uma prova cronometrada.
5. Se aprovado, o sistema gera um certificado com URL publica de verificacao.

O produto existe para separar duas coisas que normalmente andam juntas em plataformas educacionais tradicionais: aprender e comprovar. Aqui, aprender continua gratuito; a cobranca acontece apenas no momento da avaliacao e emissao do certificado.

## Codemap

Esta secao deve ajudar uma pessoa nova no projeto a localizar rapidamente o tipo de codigo que precisa alterar.

### `app/`

Camada de entrada do sistema. Reune rotas, paginas, controllers, handlers e qualquer codigo que lide diretamente com HTTP, autenticacao, sessao, serializacao e renderizacao de UI.

Quando procurar nesta area:

- login, cadastro e sessao do usuario
- dashboards de aluno e admin
- formularios e endpoints publicos
- paginas de verificacao de certificado

Regra pratica: `app/` orquestra a requisicao, mas nao deve concentrar regra de negocio importante.

### `domain/`

Centro da regra de negocio. Aqui ficam os conceitos que definem o produto: `Course`, `Exam`, `Attempt`, `CreditLedger`, `Certificate`, `Verification`.

Quando procurar nesta area:

- regras de aprovacao e reprovacao
- consumo de creditos
- elegibilidade para emitir certificado
- politicas de expiracao, limite e tentativas

Regra pratica: se a logica continuaria existindo mesmo que a interface web mudasse completamente, ela provavelmente pertence em `domain/`.

### `integrations/`

Adaptadores para servicos externos. Tudo que conversa com Stripe, AbacatePay, provedores de email, storage, filas ou ferramentas antifraude deve ficar aqui.

Quando procurar nesta area:

- criacao e conciliacao de pagamentos
- webhooks externos
- emissao de recibos ou notificacoes
- upload e armazenamento de certificados

Regra pratica: `integrations/` traduz o mundo externo para o modelo interno. Ele nao deve decidir a regra de negocio principal; deve apenas executar efeitos pedidos pela camada de dominio ou aplicacao.

### `persistence/`

Mapeia o dominio para banco de dados. Inclui repositorios, queries, migracoes e qualquer codigo que saiba como salvar e recuperar estado.

Quando procurar nesta area:

- schema de tabelas
- leitura e escrita de provas, usuarios, creditos e certificados
- consultas administrativas e relatorios

Regra pratica: `persistence/` sabe como os dados sao armazenados; `domain/` sabe o que os dados significam.

### `jobs/`

Trabalhos assincronos e processos fora do request principal. Aqui entram tarefas disparadas por fila, cron ou reprocessamento.

Quando procurar nesta area:

- confirmacao tardia de pagamento
- reenvio de email
- geracao de PDF de certificado
- reconciliacao financeira

Regra pratica: se a acao nao precisa terminar durante a resposta HTTP, ela provavelmente deve viver em `jobs/`.

### `admin/`

Ferramentas internas para operacao do produto. Serve para moderacao, suporte, auditoria e gestao de catalogo.

Quando procurar nesta area:

- aprovacao de cursos
- revisao de tentativas suspeitas
- ajustes manuais de credito
- suporte a alunos

Regra pratica: `admin/` existe para operar o sistema, nao para redefinir suas regras fundamentais.

## Invariantes Arquiteturais

Estas sao as restricoes mais importantes do sistema. Muitas delas aparecem mais pela ausencia de certas dependencias do que por algum trecho explicito de codigo.

### Creditos sao o unico mecanismo de consumo

Tentativas de prova nao devem ser cobradas diretamente por plano, assinatura ou permissao ad hoc. Todo consumo economico deve passar por `CreditLedger` ou estrutura equivalente.

### Certificado nasce de uma tentativa concluida

Um certificado valido sempre precisa apontar para uma tentativa de prova que foi finalizada e aprovada. Nao deve existir emissao manual sem trilha de auditoria.

### Verificacao publica nao depende de autenticacao

A consulta de autenticidade do certificado precisa funcionar para terceiros. A pagina publica de verificacao e parte central do produto e nao deve depender de login.

### Pagamento confirmado e diferente de pagamento iniciado

O sistema nao concede creditos com base apenas em intencao de pagamento. A liberacao de saldo deve acontecer somente apos confirmacao pelo gateway ou reconciliacao confiavel.

### Integracoes externas ficam nas bordas

Stripe, AbacatePay, email, storage e outros servicos externos nao devem vazar para dentro da regra de negocio principal. O dominio deve depender de abstracoes, nao de SDKs externos.

## Diferenças Importantes

### Prova vs. pagamento

O fluxo de prova depende da existencia de credito disponivel, mas nao precisa conhecer detalhes do gateway que originou esse credito. Essa separacao reduz acoplamento entre experiencia academica e faturamento.

### Certificacao vs. verificacao

Gerar um certificado e uma decisao interna. Verificar um certificado e uma capacidade publica. Essas duas partes andam juntas, mas devem evoluir separadamente.

### Operacao interna vs. experiencia do aluno

Ferramentas administrativas podem corrigir dados, investigar fraude e dar suporte, mas nao devem criar atalhos que contornem invariantes centrais do dominio sem registro auditavel.