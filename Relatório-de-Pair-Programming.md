## Relatório de Pair Programming: 
**Projeto: Nexus – Jornal do Commercio**

### Fase 1: Implementação de sistemas funcionais

O nosso primeiro objetivo foi aumentar o engajamento dos leitores. Para isso, implementamos um sistema de comentários do zero.

* **Banco de Dados (`models.py`):** Criamos a nova classe `Comentario`, estabelecendo as relações corretas com os modelos `Noticia` e `User`.
* **Lógica de Back-end (`views.py`):** Modificamos a view `detalhe_noticia` para ela fazer duas coisas novas: buscar e exibir os comentários existentes (GET) e processar e salvar novos comentários (POST).
* **Interface (`detalhe.html`):** Adicionamos a nova seção de comentários no template, incluindo o formulário de envio e a lista de comentários.
* **Moderação (`admin.py`):** Registramos o modelo `Comentario` no painel de admin, permitindo a moderação pela equipe do jornal.

---

### Fase 2: Refatoração Visual Completa (O "Novo Design")

Com as funcionalidades prontas, nosso foco mudou para o objetivo de "modernização". Decidimos que o site precisava de uma nova identidade visual, mais profissional e inspirada em portais de notícia de referência.

* **Fundação (`style.css` e `base.html`):**
    * Reconstruímos o `style.css` do zero, introduzindo Variáveis CSS (`:root`), uma paleta de cores profissional e uma tipografia de jornal (`Merriweather` e `Lato`).
    * Reestruturamos o `base.html`, tornando-o semântico e adicionando um cabeçalho responsivo.
* **JavaScript (`main.js`):** Implementamos a lógica para fazer o menu "hambúrguer" (mobile) funcionar.
* **Templates (HTML):**
    * **`home.html`:** Transformamos a lista de notícias em um "grid de notícias" (`noticias-container`) moderno.
    * **`detalhe.html`:** Redesenhamos a página do artigo com foco em legibilidade e estilizamos a nova seção de comentários.
    * **`pesquisa.html` e `salvos.html`:** Garantimos que essas páginas usassem os mesmos estilos, criando uma experiência coesa.

---

### Fase 3: A Batalha do Deploy na Azure

Esta foi, talvez, a fase mais desafiadora e que exigiu maior persistência. Mover o projeto de um ambiente local (`runserver`) para um servidor de produção ao vivo na Azure foi uma maratona de engenharia.

* **Horas de Debugging:** Passamos horas e horas diagnosticando problemas que só aparecem em produção. A diferença entre `DEBUG=True` e `DEBUG=False` se mostrou imensa.
* **Múltiplas Tentativas:** Tentamos várias formas de fazer o deploy funcionar. O fluxo de "GitHub Actions" precisou ser ajustado e reajustado, pois cada falha no "workflow" exigia uma nova investigação e um novo `commit`.
* **O Desafio dos Arquivos Estáticos:** O maior obstáculo foi fazer o servidor da Azure encontrar e carregar nossos novos arquivos de design (`style.css` e `main.js`). Isso nos levou a uma profunda investigação sobre como o WhiteNoise e o comando `collectstatic` funcionam em um ambiente de produção.
* **Configuração e Migração:** Tivemos que garantir que as variáveis de ambiente, a conexão com o banco de dados de produção (PostgreSQL) e as migrações (`migrate`) estavam sendo executadas na ordem correta no servidor.
* **A Vitória:** No final, após uma sessão de debugging persistente, analisando logs de build e testando diferentes configurações, conseguimos a configuração perfeita. O deploy foi concluído com sucesso e o site profissional que havíamos desenhado finalmente estava no ar para o público.

---

### Fase 4: Nova Funcionalidade de Acessibilidade

Com o site no ar e estável, implementamos uma nova história focada em "acessibilidade" e "inovação".

* **Funcionalidade:** Adicionamos Controles de Acessibilidade no cabeçalho do site.
* **Ações:**
    * **`base.html`:** Adicionamos os três novos botões: `A-` (Diminuir Fonte), `A+` (Aumentar Fonte) e `◐` (Alto Contraste).
    * **`main.js`:** Escrevemos a lógica para fazer os botões alterarem o tamanho da fonte e aplicarem a classe `alto-contraste` no `body`.
    * **`style.css`:** Adicionamos os estilos para os botões e todas as regras que definem o modo de alto contraste.
* **Teste e Deploy:** Testamos a funcionalidade localmente e a enviamos para a produção (`git push`), que agora funcionava de primeira graças ao esforço da Fase 3.

---

### Fase 5: Identidade Visual e Marca (Nexus)

A fase final foi dedicada a dar "alma" e personalidade ao projeto, alinhando o desenvolvimento técnico com a visão criativa da equipe de design.

* **Implementação do Prototipado:** Traduzimos o protótipo de alta fidelidade criado pelas designers para código real (HTML/CSS), garantindo que espaçamentos, cores e hierarquia visual fossem respeitados pixel-perfect.
* **Criação da Marca "Nexus":** Integramos a nova identidade da marca, batizada de "Nexus". O nome reflete o objetivo central do projeto: ser o ponto de conexão e convergência entre a informação confiável e a comunidade de leitores.
* **Correção de Pendências:** Corrigimos bugs apontados pelo Bug Tracker e finalizamos a implementação do Rádio Jornal.

---

### Fase 6: Conclusão do Projeto e Aprendizados

Após corrigir os últimos detalhes do site e consolidar todas as funcionalidades planejadas, concluímos oficialmente o desenvolvimento do projeto. Esta fase final representou não apenas o encerramento técnico do Nexus, mas também a consolidação de um ciclo intenso de evolução pessoal e profissional.

* **Aprendizado Técnico:** Aprofundamos nossos conhecimentos em Django, desenvolvimento web, deploy em produção e boas práticas de engenharia de software.
* **Trabalho em Equipe:** Aprendemos a colaborar de forma eficiente, dividir responsabilidades, revisar código e alinhar decisões com maturidade.
* **Soft Skills:** Evoluímos em comunicação, organização, resiliência e tomada de decisão — habilidades essenciais no mercado de tecnologia.
* **Métodos de Desenvolvimento:** Experimentamos na prática fluxo de versionamento, gestão de backlog, criação de histórias de usuário e integração contínua.
* **Experiência Real de Mercado:** Vivenciamos um cenário completo de desenvolvimento profissional: desde a construção da solução, refatoração visual, debugging crítico e deploy, até a entrega final ao cliente.

Finalizamos o projeto muito felizes com tudo o que aprendemos ao longo dessa jornada e orgulhosos do resultado entregue.

---
