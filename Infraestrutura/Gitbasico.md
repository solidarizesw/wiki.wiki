## **Git e Github: primeiros passos**


Antes de abordar o uso do Git e do Github vamos definir as duas ferramentas de maneira simples: 

Git é um sistema de controle de versões distribuído, usado principalmente no desenvolvimento de software, mas pode ser usado para registrar o histórico de edições de qualquer tipo de arquivo. [Wikipédia]

O que isso quer dizer? O git é capaz de controlar as alterações feitas em qualquer arquivo. Isso é especialmente importante no trabalho com desenvolvimento, onde a implementação de uma nova função pode gerar problemas no software, e gerar a necessidade de retornar a versão anterior para corrigir erros.

Já o GitHub é uma plataforma de hospedagem de código-fonte com controle de versão usando o Git. Ele permite que programadores, utilitários ou qualquer usuário cadastrado na plataforma contribuam em projetos privados e/ou Open Source de qualquer lugar do mundo. [Wikipédia]

O github funciona como um repositório online para o código, utilizando o git, e mais do que isso, ainda como uma interface web para utilização do git, com diversas ferramentas extras.

### Instalando o git

Para realizar a instalação do git basta visitar a página do de downloads do [Git](https://git-scm.com/downloads), e escolher seu sistema para fazer o download e a instalação. 

Grande parte das distribuições linux voltadas para usuários já vem com a ferramenta instalada. Você pode verificar se já possui o git instalado em sua máquina abrindo uma sessão de terminal e usando o comando:

`git --version`

Caso seja retornado algo como "git version X.XX.X" você já possui o git instalado.

### Configurando um usuário

Antes de iniciar o uso do git, você deverá configurar um usuário, que realizará as alterações nos projetos para isso use os comandos:

```
git config --global user.name "William.Souza"
git config --global user.email "meu.email@gmail.com"
```
Substituindo pelo seu usuário e e-mail da conta do github.

### Criando um repositório

Podemos criar um repositório apenas localmente (em nossa máquina, usando o git) com o simples comando:

`git init`

Ao usar esse comando é criada uma pasta oculta chamada ".git" no diretório atual onde são salvos todos os arquivos do controle de versão.

Para ligar o seu repositório criado ao github, você deve ir até o site do github na aba "Repositories" e criar um novo repositório clicando em "New". Como na figura abaixo:

![NovoRepositório](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/novoRepositorio.png)

Na janela que segue de um nome ao seu repositório e clique em "Create repository" no fim da página. Não marque a caixa de README pois você pode criar conflitos com o repositório local caso faça isso (por exemplo, seu repositório no github terá o readme e o local não terá o readme e terá arquivos diferentes, gerando assim conflitos de versão).

Assim que você cria o repositório o próprio github apresenta os passos para que você possa sincronizar seu repositório local com o repositório no github:

![sincronizar](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/sincronizarGithub.png)

Como já inicializamos o repositório com o git init basta realizar os demais comandos descritos no primeiro bloco da página do github.

Explicaremos a função desses comandos no decorrer da page.

### Adicionando arquivos e mudanças ao repositório 

O git (e consequentemente o github) não monitora todos os arquivos da sua pasta/ repositório local. A função dele é apenas monitorar e controlar as versões e alterações dos arquivos (ou diretórios) que você ordena que ele monitore através do comando:

`git add <arquivo>`

Como grande parte das vezes desejamos que ele monitore todos os arquivos e subdiretórios usamos como argumento para o git add um "." que indica todo o diretório atual. 

O add também tem a função de "empacotar" as alterações feitas em um arquivo, preparando ele para um commit. Então sempre antes de realizar o commit será necessário usar o add. 

Também podemos indicar ao git quais arquivos ignorar através de um arquivo chamado .gitignore, esse arquivo é especialmente útil quando utilizamos frameworks e não desejamos que o git coloque em nosso repositório todas as dependências do framework. 

Quando realizamos alterações em algum arquivo que está sendo monitorado pelo git, e desejamos salvar essas alterações, utilizamos o commit. 

O commit serve como um "checkpoint" na linha do tempo do projeto. Depois de realizados diversos commits, é possível voltar a qualquer commit feito no passado, e cada commit recebe um commit-id único. Isso significa que é possível desfazer quaisquer alterações nos arquivos monitorados. Usamos o commit da seguinte maneira:

`git commit -m "mensagem"`

Onde mensagem é uma mensagem curta que indica o commit feito, ou seja, as alterações realizadas.

 Também podemos usar o commit juntamente com o add de uma só vez, dispensando assim a necessidade de ter de usar o comando add antes do commit (como uma espécie de atalho):

`git commit -am "mensagem"`

### Monitorando Alterações no projeto

Para monitorar o estado das alterações no nosso projeto utilizamos o comando:

`git status`

Ele informa sobre arquivos que não estão sendo monitorados e alterações que ainda não sofreram commit no projeto.

Para visualizar todos os commits feitos no projeto usamos:

`git log`

Que nos mostra o commit-id de cada commit, seu autor, data e mensagem.

Quando desejamos ver detalhes de um commit específico e as mudanças realizadas por ele usamos o comando:

`git show <commit-id>`

Ele mostra os mesmos detalhes do git log, e mostra também as diffs (diferenças) entre o commit que está sendo mostrado e o anterior. 

### Desfazendo alterações voltando a um commit anterior

Para desfazer alterações após feito um commit delas no projeto utilizamos o git checkout. O git checkout tem a função de atualizar arquivos na árvore de trabalho para corresponder à versão no índice ou na árvore especificada. Ou seja, ele muda os arquivos com os quais estamos trabalhando. 

Para desfazer alterações podemos usá-lo da seguinte forma:

`git checkout <commit-id> -- <arquivo>`

Bastando substituir commit-id pelo id do commit para onde se deseja voltar, e arquivo pelo arquivo que se deseja desfazer as alterações.

O checkout também será usado mais a frente, quando tratarmos de branchs.

### Clonando repositórios e atualizando repositórios remotos

Para clonar um repositório diretamente do github, obtendo assim uma cópia local desse repositório utilizamos o comando:

`git clone <url do repositorio>`

Basta copiar a url do repositório que se deseja clonar direto do github, conforme a imagem: 

![gitClone](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/gitClone.png)

Note que após clonar um repositório remoto não será necessário inicializá-lo localmente, ele já estará com sua origem remota e sua pasta .git configurada.

Para manter seu repositório local atualizado utilize o comando:

`git pull`

Esse comando atualiza o repositório local de acordo com todos os commits realizados remotamente. É importante usar o pull antes de iniciar o trabalho no projeto, em casos em que diversas pessoas trabalham no mesmo projeto, para evitar que sejam criados conflitos dentro do projeto. 

### Subindo seus commits locais para o repositório remoto (no github)

Para subir um arquivo para um repositório no github você deve usar:

`git push -u origin master`

Esse comando indica que seu branch atual (origin) deve atualizar o seu branch master no github. Após utilizado a primeira vez o comando (configurando a branch master) podemos reduzir o comando para apenas: 

`git push`

Será solicitado seu usuário do github e a senha. Para evitar que você tenha que fornecer suas credenciais diversas vezes você pode usar o comando:

`git config credential.helper store`

Que irá gravar suas credenciais evitando que precise ficar digitando elas diversas vezes. Após usar o store você deverá digitar a credencial mais uma vez apenas quando usar o push, para que elas possam ser gravadas.

### Utilizando Branchs

Branching (ou ramificação) é a duplicação de um objeto sob controle de versão, para que as modificações possam ocorrer em paralelo ao longo de várias ramificações. [Wikipedia]. Ou seja, os branchs são utilizados para trabalhar sobre o código sem afetar o original.

Na prática o git utiliza um ponteiro para um commit anterior como branch, o que torna os branchs extremamente leves.

Para criarmos uma branch no repositório local utilizando o git podemos usar o comando:

`git branch <nome>`

onde nome é o nome que será dado a nova branch.

Após termos criado a branch utilizamos o checkout para mudarmos da branch atual para a branch que desejamos utilizar:

`git checkout <branch>`

onde branch é o nome da nova branch que criamos.

Podemos também abreviar a criação e mudança utilizando o comando:

`git checkout -b <branch>`

que irá criar a branch e mudar diretamente para ela. 

Para ver os branchs existentes use:

`git branch`

Provavelmente quando você finalizar as alterações em seu código irá desejar juntá-lo ao código principal. Isso é feito através do merge:

`git merge`

E após ter utilizado o merge e atualizado o código principal do seu projeto você pode deletar seu branch utilizando:

`git branch -d <branch>`

### Fork de projetos

Muitas vezes desejamos contribuir em projetos Open-source no github, ou mesmo precisamos clonar algum código, editá-lo e retornar o código para o repositório principal, mas não podemos realizar um branch no código principal. 

Para estas situações utilizamos o Fork. O Fork clona o repositório do projeto em que é realizado para a nossa conta de usuário do github, para que possamos mexer no projeto da maneira que desejarmos e, se for a intenção, realizar um pull-request.

Para realizar um fork basta clicar em fork na parte superior direita na página do projeto que deseja, e escolher seu usuário na janela que irá surgir: 

![fork](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/fork.png)

O repositório será copiado para os repositórios do seu usuário no github. Após isso é interessante clonar o repositório localmente para sua máquina para trabalhar nele. 

Quando você realiza um fork, seu repositório não se mantém atualizado com o repositório original. Você deve configurar isso (após clonar o repositório) utilizando um remote além do padrão que é o origin.

Normalmente o nome utilizado para esse remote é upstream, e você pode configurá-lo com o seguinte comando:

 `git remote add upstream <url>`

 basta substituir a url pela url do repositório de onde foi feito o fork.

Após configurar o remote basta realizar o pull no remote upstream, e o push para seu repositório no github, para que ele fique atualizado:

```
git pull upstream master
git push origin master
```

Nas próximas pages iremos tratar sobre as issues do Github e sobre os Projetos.


### Autor: William Souza (solidarize-sw)
### Fontes: 
* ### https://brorlandi.github.io/2017/03/12/Git-primeiros-passos/
* ### https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/
* ### https://www.youtube.com/watch?v=2alg7MQ6_sI&feature=youtu.be
* ### https://confluence.atlassian.com/bitbucket/branching-a-repository-223217999.html
* ### https://guides.github.com/