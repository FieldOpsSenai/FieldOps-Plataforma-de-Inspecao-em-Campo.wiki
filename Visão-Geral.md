<html><body>
<!--StartFragment--><html><head></head><body><h1>01 — Visão Geral</h1><h2>1. Visão geral</h2><h3>1.1 Nome do produto</h3><p><strong>FieldOps — Plataforma de Inspeção em Campo</strong></p><h3>1.2 Resumo executivo</h3><p>O <strong>FieldOps</strong> é uma plataforma digital destinada ao <strong>planejamento, execução, acompanhamento e revisão de inspeções técnicas realizadas em campo</strong>.</p><p>A solução tem como objetivo substituir processos baseados em formulários impressos, planilhas, mensagens e registros informais por um <strong>fluxo digital integrado, padronizado e rastreável</strong>.</p><p>Os técnicos de campo utilizarão um aplicativo mobile para:</p><ul><li><p>consultar as inspeções atribuídas;</p></li><li><p>identificar equipamentos;</p></li><li><p>executar checklists;</p></li><li><p>registrar respostas e observações;</p></li><li><p>capturar fotografias e outras evidências;</p></li><li><p>registrar a localização da inspeção;</p></li><li><p>trabalhar mesmo sem conexão com a internet;</p></li><li><p>sincronizar os dados posteriormente com o servidor.</p></li></ul><p>Administradores e supervisores utilizarão uma <strong>interface administrativa web</strong> para:</p><ul><li><p>cadastrar clientes, locais e equipamentos;</p></li><li><p>gerenciar usuários e perfis;</p></li><li><p>criar e versionar modelos de inspeção;</p></li><li><p>agendar e atribuir inspeções;</p></li><li><p>acompanhar a execução;</p></li><li><p>analisar respostas e evidências;</p></li><li><p>acompanhar não conformidades;</p></li><li><p>aprovar ou reprovar inspeções.</p></li></ul><p>Uma <strong>API REST central</strong> será responsável por concentrar as regras de negócio, autenticação, autorização, persistência, auditoria e integração entre o aplicativo mobile e a interface administrativa.</p><hr><h2>1.3 Visão do produto</h2><blockquote><p>Para organizações que precisam executar inspeções técnicas de forma padronizada e rastreável, o <strong>FieldOps</strong> é uma plataforma integrada que permite planejar, executar e revisar inspeções em campo, inclusive em situações sem conexão com a internet.</p><p>Diferentemente de formulários em papel, planilhas ou aplicativos genéricos, o FieldOps conecta a operação realizada pelo técnico à gestão administrativa, mantendo evidências, histórico, localização e regras de negócio em um único fluxo digital.</p></blockquote><hr><h2>1.4 Componentes da solução</h2><p>A solução é composta por quatro componentes principais:</p><h3>📱 Aplicativo mobile</h3><p>Aplicação destinada principalmente aos <strong>técnicos de campo</strong>.</p><p><strong>Principais responsabilidades:</strong></p><ul><li><p>Autenticação e gerenciamento da sessão;</p></li><li><p>Consulta das inspeções atribuídas;</p></li><li><p>Identificação de equipamentos por QR Code;</p></li><li><p>Execução de checklists dinâmicos;</p></li><li><p>Captura de fotografias;</p></li><li><p>Registro de observações e não conformidades;</p></li><li><p>Captura de localização;</p></li><li><p>Armazenamento local;</p></li><li><p>Funcionamento offline;</p></li><li><p>Sincronização com o servidor.</p></li></ul><hr><h3>🖥️ Interface administrativa web</h3><p>Aplicação destinada a <strong>administradores e supervisores</strong>.</p><p><strong>Principais responsabilidades:</strong></p><ul><li><p>Gerenciamento de usuários e perfis;</p></li><li><p>Cadastro de clientes, locais e equipamentos;</p></li><li><p>Criação e versionamento de modelos de inspeção;</p></li><li><p>Agendamento e atribuição de inspeções;</p></li><li><p>Acompanhamento do andamento das inspeções;</p></li><li><p>Visualização de respostas e evidências;</p></li><li><p>Revisão dos resultados;</p></li><li><p>Aprovação e reprovação de inspeções;</p></li><li><p>Acompanhamento de não conformidades;</p></li><li><p>Consulta de indicadores.</p></li></ul><hr><h3>🔌 API REST</h3><p>Aplicação central responsável pela <strong>segurança, regras de negócio e persistência dos dados</strong>.</p><p><strong>Principais responsabilidades:</strong></p><ul><li><p>Autenticação e autorização;</p></li><li><p>Validação das operações;</p></li><li><p>Aplicação das regras de negócio;</p></li><li><p>Persistência em banco de dados;</p></li><li><p>Upload e consulta de evidências;</p></li><li><p>Sincronização de dados;</p></li><li><p>Registro de histórico e auditoria;</p></li><li><p>Fornecimento de dados para as aplicações mobile e web;</p></li><li><p>Documentação e disponibilização do contrato da API.</p></li></ul><hr><h3>🗄️ Infraestrutura de dados</h3><p>Camada responsável pela persistência dos dados e armazenamento das evidências.</p><p><strong>Principais componentes:</strong></p><ul><li><p><strong>PostgreSQL</strong> — persistência dos dados centrais;</p></li><li><p><strong>SQLite</strong> — persistência local no dispositivo;</p></li><li><p><strong>Object Storage</strong> — armazenamento de arquivos e evidências;</p></li><li><p><strong>Logs e auditoria</strong> — rastreabilidade das operações;</p></li><li><p><strong>Ambientes separados</strong> — desenvolvimento, teste e produção.</p></li></ul><hr><h2>1.5 Fluxo principal do produto</h2><p>O FieldOps cobre o fluxo desde a preparação de uma inspeção até sua revisão e aprovação final:</p><pre><code class="language-text">Configuração administrativa
          ↓
Criação do modelo de inspeção
          ↓
Agendamento e atribuição
          ↓
Disponibilização ao técnico
          ↓
Execução em campo
          ↓
Registro de respostas e evidências
          ↓
Sincronização
          ↓
Revisão do supervisor
          ↓
Aprovação ou solicitação de correção
</code></pre><p>Esse fluxo representa o <strong>processo principal de negócio do MVP</strong>.</p><hr><h2>1.6 Escopo do MVP</h2><p>O MVP deverá permitir a demonstração completa do fluxo principal da plataforma.</p><h3>Fluxo esperado</h3><ol><li><p>O administrador cadastra os dados básicos;</p></li><li><p>O supervisor cria um modelo de inspeção;</p></li><li><p>O supervisor agenda a inspeção e a atribui a um técnico;</p></li><li><p>O técnico recebe a inspeção no aplicativo;</p></li><li><p>O técnico executa o checklist;</p></li><li><p>O técnico registra fotos, QR Code e localização;</p></li><li><p>O técnico consegue continuar a execução temporariamente sem conexão com a internet;</p></li><li><p>O aplicativo armazena as operações pendentes localmente;</p></li><li><p>O aplicativo sincroniza os dados quando a conexão estiver disponível;</p></li><li><p>O supervisor revisa o resultado;</p></li><li><p>O supervisor aprova ou reprova a inspeção.</p></li></ol><p>O objetivo do MVP é demonstrar o <strong>ciclo completo de uma inspeção</strong>, desde sua configuração administrativa até sua conclusão e revisão.</p><hr><h2>1.7 Fora do escopo do MVP</h2><p>Os seguintes recursos <strong>não fazem parte dos requisitos obrigatórios da primeira versão</strong>:</p><ul><li><p>Aplicativo mobile exclusivo para clientes;</p></li><li><p>Portal público;</p></li><li><p>Multiempresa com isolamento completo de dados;</p></li><li><p>Pagamentos ou faturamento;</p></li><li><p>Roteirização automática de equipes;</p></li><li><p>Transmissão contínua da localização do técnico;</p></li><li><p>Chamadas de vídeo;</p></li><li><p>Armazenamento de vídeos longos;</p></li><li><p>Assinatura eletrônica com validade jurídica;</p></li><li><p>Geração avançada de relatórios regulatórios;</p></li><li><p>Integrações com ERPs;</p></li><li><p>Inteligência artificial para diagnóstico automático;</p></li><li><p>Integração com sensores IoT;</p></li><li><p>Resolução colaborativa de conflitos complexos de sincronização.</p></li></ul><p>Esses recursos poderão ser avaliados em versões futuras, conforme a evolução do produto e as necessidades do negócio.</p><hr><h2>1.8 Premissas</h2><p>Para o desenvolvimento da primeira versão, são consideradas as seguintes premissas:</p><ul><li><p>O <strong>Android</strong> será a plataforma mobile prioritária;</p></li><li><p>O aplicativo poderá ser executado em outros ambientes suportados pelo Expo, porém a validação obrigatória será realizada em Android;</p></li><li><p>O sistema será utilizado inicialmente por uma organização operadora responsável pela execução de inspeções para diferentes clientes;</p></li><li><p>Cada inspeção terá um único técnico responsável no MVP;</p></li><li><p>O supervisor será responsável pela revisão do resultado;</p></li><li><p>Cada equipamento poderá ser identificado por um QR Code único;</p></li><li><p>As inspeções serão baseadas em modelos previamente configurados;</p></li><li><p>O aplicativo deverá preservar dados não sincronizados mesmo após ser encerrado;</p></li><li><p>A API será considerada o <strong>sistema oficial de registro</strong> após a sincronização dos dados.</p></li></ul><hr><h2>1.9 Glossário</h2>
Termo | Definição
-- | --
Cliente | Organização atendida pela empresa responsável pela execução das inspeções.
Local | Unidade, planta, prédio, setor ou área pertencente a um cliente.
Equipamento | Ativo físico que poderá ser submetido a uma inspeção.
Modelo de inspeção | Estrutura reutilizável que define seções, itens e tipos de resposta de uma inspeção.
Inspeção | Instância de um modelo de inspeção agendada para um local ou equipamento.
Checklist | Conjunto de itens que devem ser respondidos durante a execução de uma inspeção.
Evidência | Arquivo ou registro utilizado para comprovar uma resposta, condição ou ocorrência identificada durante a inspeção.
Não conformidade | Situação identificada durante a inspeção que não atende a um requisito ou condição esperada.
Sincronização | Processo de troca de dados e operações entre o dispositivo e o servidor.
Snapshot | Cópia imutável do modelo de inspeção utilizada como referência por uma inspeção específica.
Outbox | Fila local de operações que aguardam sincronização e envio ao servidor.
MVP | Minimum Viable Product — menor versão do produto capaz de demonstrar o fluxo de valor principal.

<hr><h2>1.10 Resumo da arquitetura</h2><p>De forma simplificada, o FieldOps pode ser representado pela seguinte estrutura:</p><pre><code class="language-text">┌─────────────────────┐
│   Aplicativo Mobile │
│      (Técnico)      │
└──────────┬──────────┘
           │
           │ HTTPS / API REST
           │
┌──────────▼──────────┐
│       API REST      │
│ Regras de Negócio   │
│ Auth / Auditoria    │
│ Sincronização       │
└──────┬─────────┬────┘
       │         │
       │         │
┌──────▼────┐  ┌─▼────────────────┐
│ PostgreSQL│  │ Object Storage   │
│ Dados     │  │ Evidências       │
│ centrais  │  │ Fotos / Arquivos │
└───────────┘  └──────────────────┘
       ▲
       │
       │
┌──────┴──────────────┐
│ Interface Web       │
│ Administradores     │
│ e Supervisores      │
└─────────────────────┘

        Dispositivo
        ┌──────────────┐
        │    SQLite    │
        │ Dados locais │
        │   + Outbox   │
        └──────────────┘
</code></pre><p>A arquitetura permite que o aplicativo mobile opere de maneira <strong>offline-first</strong>, mantendo temporariamente os dados no dispositivo e realizando a sincronização com a API quando houver conectividade.</p><hr><h2>1.11 Objetivo desta documentação</h2><p>Esta wiki tem como objetivo centralizar as informações técnicas e funcionais necessárias para <strong>entender, executar, desenvolver, testar e manter o FieldOps</strong>.</p><p>As próximas páginas detalharão a arquitetura, configuração do ambiente, estrutura dos projetos, regras de negócio, banco de dados, autenticação, sincronização offline, desenvolvimento e processos de deploy.</p></body></html><!--EndFragment-->
</body>
</html>