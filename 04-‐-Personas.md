<html><body>
<!--StartFragment--><html><head></head><body><h1>04 — Personas</h1><h2>4. Personas</h2><p>As personas são representações fictícias criadas para orientar decisões de produto, experiência do usuário e arquitetura da solução. Elas representam perfis de utilização esperados e <strong>não correspondem a pessoas reais</strong>.</p><p>As personas do FieldOps foram definidas considerando os diferentes papéis envolvidos no ciclo de uma inspeção:</p><ul><li><p><strong>Técnico de campo</strong> — executa a inspeção;</p></li><li><p><strong>Supervisora de inspeções</strong> — planeja, acompanha e revisa;</p></li><li><p><strong>Administradora do sistema</strong> — mantém os dados, usuários e permissões;</p></li><li><p><strong>Responsável do cliente</strong> — consulta os resultados e acompanha pendências.</p></li></ul><hr><h2>4.1 Carlos — Técnico de campo</h2><blockquote><p><strong>Perfil principal do aplicativo mobile</strong></p></blockquote>
Atributo | Descrição
-- | --
Idade | 34 anos
Contexto | Realiza inspeções em equipamentos instalados em diferentes locais.
Dispositivo | Smartphone Android corporativo ou pessoal.
Ambiente | Campo, indústria, áreas externas e locais com conectividade instável.
Frequência de uso | Diária.
Principal canal | Aplicativo mobile.

<blockquote><p><strong>Observação:</strong> "Indireto" significa que a persona utiliza as funcionalidades fornecidas pela API por meio de uma aplicação cliente, sem necessariamente interagir diretamente com a API.</p></blockquote><hr><h2>4.6 Priorização das personas no MVP</h2><p>Nem todas as personas terão o mesmo nível de participação na primeira versão.</p><h3>Prioridade alta</h3><p><strong>Carlos — Técnico de campo</strong></p><p>É o principal usuário do aplicativo mobile e está diretamente relacionado ao objetivo de permitir a execução das inspeções em campo, inclusive offline.</p><p><strong>Marina — Supervisora</strong></p><p>É responsável pelo planejamento, acompanhamento e revisão das inspeções, sendo essencial para completar o fluxo principal do MVP.</p><h3>Prioridade média</h3><p><strong>Ana — Administradora</strong></p><p>É necessária para manter os dados estruturais, usuários e permissões, mas sua frequência de utilização tende a ser menor que a dos técnicos e supervisores.</p><h3>Prioridade futura</h3><p><strong>Roberto — Responsável do cliente</strong></p><p>O perfil poderá existir desde o início no modelo de autorização e domínio da aplicação, porém seu <strong>portal dedicado não faz parte do MVP</strong>.</p><p>No MVP, os resultados poderão ser apresentados ou exportados pelo supervisor.</p><hr><h2>4.7 Decisão de escopo</h2><p>O perfil <strong>Cliente</strong> poderá existir no modelo de autorização da plataforma desde as primeiras versões, permitindo que a arquitetura seja preparada para sua futura utilização.</p><p>Entretanto, o desenvolvimento de um <strong>portal completo para clientes</strong> está fora do escopo do MVP.</p><p>Essa decisão permite preservar a possibilidade de evolução futura sem aumentar desnecessariamente a complexidade da primeira versão.</p><p>O fluxo do MVP permanece concentrado nos seguintes atores:</p><pre><code class="language-text">       Administrador
             │
             ▼
        Configuração
             │
             ▼
         Supervisor
             │
       Atribuição
             │
             ▼
          Técnico
             │
       Execução
             │
             ▼
       Sincronização
             │
             ▼
         Supervisor
             │
      Revisão / Decisão
             │
        ┌────┴────┐
        ▼         ▼
    Aprovada   Correção
</code></pre><p>Dessa forma, as personas estão diretamente relacionadas ao fluxo de valor definido para o MVP, enquanto o perfil do cliente permanece como uma <strong>extensão planejada da plataforma</strong>.</p></body></html><!--EndFragment-->
</body>
</html>