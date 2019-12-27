## **Criando uma aplicação utilizando uma Dockerfile**
***

Para seguir essa page vocẽ deverá ter o Docker instalado em sua máquina. Vocẽ pode instalar o Docker seguindo a page [instalando o Docker](https://github.com/solidarizesw/wiki/wiki/Docker).

### Dockerfile

O Dockerfile é um arquivo utilizado para determinar as configurações de uma determinada imagem docker que se deseja construir. 

Ele utiliza uma sintaxe conhecida como [Groovy](http://groovy-lang.org/) para sua escrita. 

Aprenderemos aqui a criar um container para um site. Para isso será necessário realizar as operações:

1. Definir uma imagem oficial como base para ser modificada.

Para definir a imagem que será utilizada usaremos o comando FROM seguido do nome da imagem, no caso o nginx:

`FROM nginx`

2. Definir informações para a imagem (versão, descrição e autor/responsável).

Para definir as informações da imagem usaremos a instrução LABEL:

`LABEL version="1.0.0" description="Disponibilizando site com NGINX" maintainer="William Souza<williamguilhermesouza@gmail.com>"`

3. Criar a pasta onde serão enviados os arquivos carregados pelo site.

Para criar a pasta onde poderão ser salvos arquivos enviados pelos usuários (uploads) podemos utilizar a instrução RUN, que executa um comando no container no momento de sua criação:

`RUN cd / && mkdir Arquivos && chmod 777 -R Arquivos/`

O comando executado muda o diretório para /, então cria a pasta arquivos nesse diretório e muda suas permissões.


4. Copiar o site para a imagem.

O nginx armazena seus sites no caminho `/usr/share/nginx/html`. Então devemos copiar o nosso index.html para esse caminho para que o nginx seja capaz de disponibilizá-lo. Para isso utilizaremos o comando COPY:

`COPY ./index.html /usr/share/nginx/html/`

No nosso caso, o index.html está localizado na mesma pasta onde está o dockerfile, então o arquivo está localizado em `/index.html`.

5. Mapear uma pasta onde serão salva as imagens do site.

Para que as imagens salvas no container não sejam perdidas quando o container for removido, devemos criar um volume externo ao container em nosso disco, com a pasta de imagens, para isso usaremos o comando VOLUME:

`VOLUME /Arquivos/`

6. Definir em qual porta o site irá rodar.

O nginx é um servidor web, que por padrão roda na porta 80. Para que o docker possa posteriormente mapear esta porta para ser acessada no container, devemos explicitar que o container deve manter essa porta "exposta". Para isso utilizaremos o EXPOSE:

`EXPOSE 80`


7. Setar algumas variáveis de ambiente utilizadas no site.

Nosso site pode ter algumas variáveis de ambiente, para determiná-las utilizamos o ENV:

```
ENV API_URL=http://localhost:8000/api/
ENV API_BANCO=meu_site
```

8. Definir qual será a pasta de trabalho da imagem (pasta que irá conter o site).

Para definir o diretório de trabalho (semelhante ao ~ no linux) usamos o WORKDIR. Sempre que acessarmos nosso container seremos direcionados para essa pasta:

`WORKDIR /usr/share/nginx/html/`

9. Subir o NGINX para deixar o site no ar.

A instrução ENTRYPOINT define um caminho onde o comando informado em CMD deve ser executado, usaremos os dois para iniciar o nginx:

```
ENTRYPOINT ["/usr/sbin/nginx"]
CMD ["-g", "daemon off;"]
```

O container do nginx já sobe o servidor por padrão quando é iniciado, mas utilizando estes comandos garantimos que o servidor estará rodando.

Nosso Dockerfile deverá estar da seguinte maneira: 

```
FROM nginx
LABEL version="1.0.0" description="Disponibilizando site com NGINX" maintainer="William Souza<williamguilhermesouza@gmail.com>"
RUN cd / && mkdir Arquivos && chmod 777 -R Arquivos/
COPY ./index.html /usr/share/nginx/html/
VOLUME /Arquivos/
EXPOSE 80
ENV API_URL=http://localhost:8000/api/
ENV API_BANCO=meu_site
WORKDIR /usr/share/nginx/html/
ENTRYPOINT ["/usr/sbin/nginx"]
CMD ["-g", "daemon off;"]
```

Para criar a imagem a partir da Dockerfile vamos utilizar o comando build do docker:

`docker build -t williamsouza/site .`

O -t indica o nome da imagem que será criada e o . mostra o caminho para a Dockerfile.

Após a imagem ser criada basta usar o seguinte comando para rodá-la:

`docker run -d -p 80:80 --name site -e API_URL=http://api.meusite.com.br/api/ -v $PWD/site/arquivos:/Arquivos/ williamsouza/site`

Após a imagem estar rodando, bastá acessar http://localhost , para ver seu site no ar.


### Autor: William Souza (solidarize-sw)
### Fontes: 
* https://blog.geekhunter.com.br/docker-na-pratica-como-construir-uma-aplicacao/#Vamos_criar_uma_aplicacao
* https://blog.matheuscastiglioni.com.br/criando-minha-primeira-imagem-com-docker/