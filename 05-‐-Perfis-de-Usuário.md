<html><body>
<!--StartFragment--><html><head></head><body><h1>05 — Perfis de Usuário</h1><h2>5. Perfis de usuário</h2><p>Os perfis de usuário definem os diferentes níveis de acesso existentes no FieldOps e determinam quais operações cada tipo de usuário pode realizar.</p><p>A autorização será baseada em <strong>perfis (roles)</strong>, complementada pelas regras de negócio e pelo contexto da operação, como atribuição da inspeção, estado do registro e escopo operacional.</p><blockquote><p><strong>Importante:</strong> o perfil define o conjunto geral de permissões de um usuário, mas não garante acesso irrestrito a todos os registros. As regras de negócio também deverão ser avaliadas pela API.</p></blockquote><hr><h2>5.1 Perfis previstos</h2><p>O FieldOps possui os seguintes perfis de acesso:</p>
| Perfil | Código | Descrição | MVP |
| --- | --- | --- | --- |
| Administrador | ADMIN | Responsável pelo gerenciamento de usuários, permissões e dados administrativos. | Sim |
| Supervisor | SUPERVISOR | Responsável pelo planejamento, acompanhamento e revisão das inspeções. | Sim |
| Técnico | TECHNICIAN | Responsável pela execução das inspeções em campo. | Sim |
| Cliente | CLIENT VIEWER | Usuário com acesso de consulta aos resultados relacionados ao seu contexto. | Futuro |
<h3>Usuário ativo</h3><p>Usuários ativos podem autenticar-se normalmente, desde que suas credenciais sejam válidas e o acesso solicitado seja compatível com seu perfil.</p><h3>Usuário inativo</h3><p>Usuários inativos não poderão iniciar novas sessões.</p><p>A inativação <strong>não deverá excluir o usuário nem seus registros históricos</strong>.</p><p>Isso permite preservar a rastreabilidade de:</p><ul><li><p>Inspeções realizadas;</p></li><li><p>Respostas registradas;</p></li><li><p>Evidências;</p></li><li><p>Aprovações;</p></li><li><p>Alterações;</p></li><li><p>Eventos de auditoria.</p></li></ul><h3>Usuário bloqueado</h3><p>Usuários bloqueados temporariamente não poderão iniciar novas sessões enquanto o bloqueio estiver ativo.</p><p>O desbloqueio deverá ser realizado por um usuário autorizado, conforme as regras administrativas definidas pelo sistema.</p><hr><h2>5.5 Perfil × status</h2><p>Perfil e status representam conceitos diferentes.</p><pre><code class="language-text">                 USUÁRIO
                    |
          +---------+---------+
          |                   |
        PERFIL              STATUS
          |                   |
     +----+----+         +----+----------------+
     |    |    |         |         |           |
   ADMIN  SUP  TECH    ATIVO    INATIVO    BLOQUEADO
</code></pre><p><strong>Perfil</strong> determina <strong>o que o usuário pode fazer</strong>.</p><p><strong>Status</strong> determina <strong>se o usuário pode acessar o sistema naquele momento</strong>.</p><p>A autorização efetiva resulta da combinação dessas informações com as regras de negócio e o contexto do recurso solicitado.</p><hr><h2>5.6 Regra geral de autorização</h2><p>De forma simplificada, uma operação somente deverá ser executada quando todas as condições necessárias forem satisfeitas:</p><pre><code class="language-text">Usuário autenticado
        |
        v
Usuário está ativo?
        |
       Sim
        |
        v
Possui o perfil necessário?
        |
       Sim
        |
        v
Possui acesso ao recurso?
        |
       Sim
        |
        v
Operação permitida no estado atual?
        |
       Sim
        |
        v
   Executar operação
</code></pre><p>Caso qualquer uma das condições seja falsa, a API deverá rejeitar a operação.</p><p>Essa abordagem garante que a segurança não dependa exclusivamente da interface utilizada pelo usuário e estabelece uma base consistente para a evolução das regras de autorização do FieldOps.</p></body></html><!--EndFragment-->
</body>
</html>