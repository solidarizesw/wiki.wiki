## **Integrando Github, Jenkins e Docker**

Este tutorial visa a realização de uma integração básica entre o Github, como SCM (Source Code Manager), Jenkins como gerenciador de integração contínua, e o Docker como solução para virtualização das aplicações desenvolvidas.

Inicialmente, você deve realizar a criação de uma máquina virtual ubuntu 18.04 ou usar uma máquina local com esse sistema. Após isto, realize a instalação do [Jenkins](https://github.com/solidarizesw/wiki/blob/master/infraestrutura/jenkins-tutorial.pdf) e do [Docker](https://github.com/solidarizesw/wiki/wiki/Docker). Assumimos também que você já possui uma conta do github criada e seu repósitório que deseja integrar.

Com a máquina configurada e os softwares instalados, vamos abrir o jenkins, e instalar o plugin do Docker. 

### Instalando o Plugin do Docker

Para isso vá até as configurações em "Gerenciar Jenkins" no menu lateral, e então clique em "Gerenciar plugins".

Nas abas dos plugins clique em "Disponíveis", procure por "docker" no campo filtrar no canto superior direito, selecione o plugin "Docker" e clique em "Instalar sem reiniciar" na parte inferior da aplicação. Depois marque a caixa "Reinicie o Jenkins (...)" para finalizar a instalação, e logue novamente no jenkins após ele reiniciar.

### Criando um webhook

Para realizar a integração com o Github utilizaremos um webhook. Ele é configurado dentro do próprio repositório do Github que se deseja integrar, seu objetivo é que serviços eternos ao github (jenkins) sejam notificados quando ocorrem determinados eventos (o commit de código dentro do repositório por exemplo). 

Vá até o repositório que deseja integrar na aba "Settings". 

Na página de configurações, no menu lateral, clique no item "Webhooks".

Clique em "add webhook" e entre com sua senha.

No campo payload url você deve colocar o endereço que utiliza para acessar o Jenkins, acrescido de "/github-webhook/" (http://123.456.789.1:8080/github-webhook/). Em content type utilize application/json. Mantenha os demais campos e salve o webhook.

### Criando um job no Jenkins utilizando o Docker

A parte final da integração consiste em criar um job no jenkins, que receberá o gatilho para iniciar o build. Dentro do repositório deve haver uma Dockerfile (não será ensinado como criá-la) que estará armazenando as configurações da Dockerimage que será construída no build. 

Através da Dockerfile devem ser passadas todas as configurações referentes a aplicação a ser construída e executada. 

Devemos então criar um Novo job no jenkins, através do seu painel lateral. Nas opções apresentadas selecione o projeto free-style, de um nome ao seu job e clique em OK.

Você será apresentado a página de configurações. Na aba General marque Github project, e preencha o campo Project url com a url do seu repositório no github, o mesmo usado para criar o webhook.

Em gerenciamento de código fonte selecione Git,
e preencha o campo Repository URL com a url do seu repositório no github.

Em trigger de builds marque a opção "GitHub hook trigger for GITScm polling".

A aba build é a mais importante do job. Nela você é capaz de especificar o que ocorre quando um build é iniciado. No nosso caso, quando o gatilho (webhook do github) for ativado, queremos construir uma imagem com a Dockerfile presente no repositório.

Então clique em adicionar passo no build e selecione Executar shell. Na caixa que vai surgir digite:

`docker build -t [nome:versao]`

`docker run [nome:versao]`

Substitua [nome:versao] pelo nome que deseja dar para a imagem criada.

Após isto clique em Salvar na parte inferior da tela, e realize os testes necessários para verificar a integração (teste o build direto no jenkins, modificar o conteúdo do repositório para ativar o build, etc).

### Autor: William Souza (solidarize-sw)
