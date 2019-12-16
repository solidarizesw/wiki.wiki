## **Instalando o Docker no Ubuntu 18.04**


Após realizar a instalação do Ubuntu em seu servidor é interessante que sejam instaladas algumas ferramentas dentre elas o docker. Abaixo irei enumerar o que deve ser feito para instalar essa ferramenta:

Primeiro iremos atualizar o sistema:

`sudo apt-get update`

Em seguida devemos instalar os pacotes apt-transport-https, ca-certificates, curl, e software-properties-common:

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

Então devemos adicionar a chave do repositório Docker em nosso sistema:

` curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`


Depois adicionamos o repositório do Docker como fonte para o apt:

` sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable" `


E atualizamos o as listas do apt:

` sudo apt update`

E finalmente basta utilizar o próprio apt para instalar o Docker:

` sudo apt install docker-ce`

Para verificar se está tudo OK com a nossa instalação do Docker vamos rodar o hello-world do docker: 

` docker run hello-world`

Caso tenha retornado algo como:

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
... 
```

Significa que a instalação ocorreu como deveria e que o Docker está funcionando perfeitamente!

Como passo adicional (necessário para integrar ao Plugin Docker do Jenkins) podemos configurar um grupo 'docker' para utilizar o docker sem a necessidade do comando 'sudo'. 

Para isso devemos adicionar o grupo docker:

` sudo groupadd docker `

então basta adicionar ao grupo os usuários que desejamos que possam executar o docker, o comando abaixo adiciona o usuário da sessão atual:

` sudo usermod -aG docker $USER`

Para que o jenkins possa executar o docker podemos adicioná-lo também ao grupo:

` sudo usermod -aG docker jenkins`


### Autor: William Souza (solidarize-sw)
### Fonte: https://www.digitalocean.com/community/tutorials/como-instalar-e-usar-o-docker-no-ubuntu-18-04-pt