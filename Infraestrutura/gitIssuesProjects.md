## **Usando as Issues e Projects do Github**
***

A ferramenta das issues (problemas) no github é utilizada no github para acompanhar as tarefas, melhorias, e bugs dos projetos.

Os issues são o bugtracker próprio do github, e todo repositório tem sua própria seção de issues. 

Uma issue tem o seguinte formato:

![issueexemplo](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/example-issue.png)

* Uma **title** e **description** descrevem sobre qual assunto trata a issue.

* Os **labels** coloridos ajudam a incluir as issues em categorias e filtrá-las.

* O **milestone** age como um container para issues. Ele é útil para associar as issues a características específicas ou fases do projeto.

* O **assignee** (aquele a quem a issue está assigned) é responsável por trabalhar sobre a issue.

* Os **Comments** permitem a todos com acesso ao repositório darem feedback sobre a issue.

### Milestones, labels e assignees

Os milestones, labels e assignees são ferramentas boas para filtrar as issues.

Podemos mudar ou adicionar os milestones, labels e assignees através das engrenagens na barra lateral na direita:

![milelabassign](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/labels.png)

Caso você não veja esses botões, você não tem permissões no repositório, e deve pedir ao dono do repositório que o inclua como colaborador.

### Notifications, @mentions e References

Também podemos usar @mentions (menções) e references (referências) nas nossas issues.

Basta no texto utilizar o "@" junto ao nome do usuário que deseja mencionar, ou o "#" e o número da issue que quer referenciar.

Caso a issue que deseja usar como referência esteja em outro repositório basta usar o nome do repositório antes do "#". Podemos usar também o /cc (carbon copy) antes das menções.

Podemos controlar o modo como somos notificados sobre as issues nas nossas configurações do github:

![notifications](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/notifications.png)

### Ferramenta Insights

Temos também a ferramenta insights dentro de cada repositório, que tem diversos itens que nos auxiliam a gerenciar o repositório e suas issues. 

O principal item desta ferramenta é o Pulse.

O pulse ajuda de uma maneira visual o acompanhamento das e dos pull-requests do repositório dentro de um curto período de tempo, como padrão 1 semana:

![pulse](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/pulse.png)

### Fechando Issues

Quando os problemas descritos pela issue é consertado, ou o melhoramento esperado é implementado o esperado é que a issue seja fechada.

Para isso, podemos fechar a issue diretamente em sua página clicando no botão "Close issue", ou podemos fechar a issue através do próprio commit que soluciona a issue.

Para fechar a issue através do commit devemos utilizar algumas palavras chaves:

`fix, fixes, fixed, close, closes, closed, resolve, resolves, resolved`

Então ao usar uma dessas palavras, e referenciar a issue com "#" no nosso commit, iremos fechar automaticamente a issue quando o commit for para o repositório. Um exemplo:

`git commit -m "Fix error on issue #32"`

Nesse exemplo estaríamos fechando a issue 32, ao subirmos o código para o repositório.

## **Usando os Projetos para gerenciar o repositório**
***

Os projetos e seus quadros são usados para criar fluxos de trabalho personalizados adequados às necessidades da aplicação, com diversas funcionalidades.

Você pode ligar até 25 repositórios aos quadros do seu projeto. Os repositórios ligados tornam mais fácil a tarefa de adicionar issues e pul-requests aos quadros.

### Criar um quadro de projeto de usuário

Para criar um quadro de projeto para o seu usuário você deve:

1. No canto superior direito do Github, clique na sua foto de perfil e depois em Your Profile:

![avatar](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/top_right_avatar.png)

2. No topo da página do seu perfil clique em projects depois em New Project:

![user-projects-tab](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/user-projects-tab.png)

![new-project-button](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/new-project-button.png)

3. Dê um nome e uma descrição ao seu projeto:

![name-description-create-button](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/name-description-create-button.png)

4. Você também pode adicionar um template ao seu quadro do projeto, e ligar repositórios:

![project_board_template_drop_down_menu](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/project_board_template_drop_down_menu.png)

![search-to-link-repository-on-create](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/search-to-link-repository-on-create.png)

5. Clique em Create Project. Após criar o projeto, você deve criar as colunas para poder usá-lo, clicando no botão create columns. Quando criar novas colunas você deve escolher as automações do fluxo de trabalho para a coluna:

![select-automation-options-new-column](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/select-automation-options-new-column.png)

Os processos para criação de quadros de projetos para organizações e para repositórios são semelhantes a criação do quadro para o usuário, diferindo apenas que devemos partir da aba de projetos ou da organização, ou do repositório onde será criado o quadro.

Dentro dos quadros podemos movimentar as issues dentro das nossas colunas, geralmente em um modelo Kanban, onde podemos acompanhá-las de maneira visual. Basta clicar nas issues e arrastá-las entre as colunas. 

Também podemos configurar movimentações automáticas entre as colunas do quadro nesse modelo (To do, Em andamento e Done) de acordo com a tabela abaixo:

| Coluna Predefinida | Opções de Configuração |
| ------------------ | ---------------------- |
|To do (Tarefas pendentes)|* Mover todos os problemas recentemente adicionados aqui<br>* Mover todas as pull requests recentemente adicionadas aqui<br>* Mover todos os problemas reabertos aqui<br>* Mover todas as pull requests reabertas aqui
| Em andamento | * Mover todas as pull requests recentemente abertas aqui<br>* Mover todos os problemas reabertos aqui<br>* Mover todas as pull requests reabertas aqui<br>* Mover todas as pull requests que atendem ao número mínimo de revisões necessárias do branch base aqui<br>* Mover todas as pull requests que não atendem mais ao número mínimo de revisões necessárias do branch base aqui
| Done (Concluído) | * Mover todos os problemas fechados aqui<br>* Mover todas as pull requests mescladas aqui<br>* Mover todas as pull requests fechadas e não mescladas aqui

Essas automações facilitam o acompanhamento do projeto, apenas acessando o quadro.


### Autor: William Souza (solidarize-sw)

### Fontes: 

* https://guides.github.com/features/issues/

* https://blog.da2k.com.br/2015/02/18/segredos-do-github-commits-que-fecham-issues/

* https://imasters.com.br/desenvolvimento/5-dicas-sobre-issues-e-comentarios-no-github

* https://help.github.com/pt/github/managing-your-work-on-github/creating-a-project-board

