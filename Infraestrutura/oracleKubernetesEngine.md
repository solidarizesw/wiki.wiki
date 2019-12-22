## *Criando um Cluster Kubernetes através do Oracle Kubernetes Engine da Oracle*

A oracle oferece diversas ferramentas em sua plataforma de Cloud, uma delas é o oke, voltada para a criação e gerenciamento de clusters kubernetes.

Nesta page iremos criar um cluster kubernetes através do oke.

Para isso é importante que o tenancy onde será criado o cluster tenha recursos o suficiente livre para a criação do cluster.

### Criando a policy para o oke

Para que possamos utilizar o oke devemos atualizar as policies de nossa conta, garantindo que o oke teha acesso a todos os recursos da conta.

Para isso devemos abrir o menu lateral de navegação, no item Governance and Administration, sobre o menu Identity e clicar em Policies, como na imagem:

![policies1](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/policy1.png)

Na página que irá surgir clique em Create Policy:

![policies2](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/policy2.png)

De um nome para a policy e uma descrição e no campo 'statement' coloque a regra:

`Allow service OKE to manage all-resources in tenancy`

Após isso clique em Create no final da página:

![policies3](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/policy3.png)

### Criando o cluster com o oke

Após ter criado a policy, e o oke poder gerenciar os recursos do tenancy, iremos utilizá-lo para a criação de um cluster.

Vamos abrir o menu lateral de navegação, no item Solutions and Plataform, sobre o menu Developer Services e clicar em Container Clusters (OKE), como na imagem:

![okecluster](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/okecluster.png)

Na página seguinte basta clicar em Create Cluster, e escolher o modo como deseja criar o cluster na janela de diálogo que se abre, temos 2 modos a escolher:

* **Quick Create**: No modo quick create, todos os recursos necessários ao funcionamento do cluster são criados junto com ele de maneira automática, isso inclui todos os recursos de rede como Virtual Cloud Network (VCN), o Internet Gateway (IG) e etc. 

* **Custom Create**: Nessa opção você cria um novo cluster em que pode especificar os recursos de rede que deverão ser usados. Para usar esta opção você já deve ter criado esses recursos previamente.

Usaremos o modo Quick Create, após escolher o modo basta clicar em Launch Workflow:

![okecluster2](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/okecluster2.png)

Na próxima tela você deve configurar algumas opções básicas do cluster, que são:

* **Name**: O nome do cluster
* **Compartment**: O compartment onde será criado o CLuster
* **Visibility Type**: O modo de visibilidade, caso escolha Public os nodes do cluster seram criados dentro de uma subnet pública, e caso escolha privado seram cirados em uma subnet privada.
* **Shape**: O shape de todos os nós criados, com os recursos descritos.
* **Number of nodes**: Quantidade de nós
* **Public SSH key**: Clicando em Show Advanced Options você terá a opção de adicionar uma chave de SSH nesse campo, para acessar seus nós privados, lembrando que para isso deve ser criado um Bastion Host (máquina dentro da Cloud usada para acessar os nós do cluster).
* **Kubernetes Labels**: Rótulos que todos os nós criados irão receber, no formato chave:valor.

* **Add-Ons**: Em add ons temos 2 itens que recomendamos que sejam habilitados, o Kubernetes Dashboard e o Helm. O dashboard ajuda a gerenciar o cluster kubernetes, com diversas informações dentro de uma interface. E o helm tem a função de ajudar no gerenciamentos das aplicações no kubernetes.

Após realizadas as configurações, basta clicar em Next, onde você poderá revisar as configurações realizadas e criar o cluster clicando em Create Cluster:

![okecluster3](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/okecluster3.png)


### Acessando Kubeconfig e utilizando o Cluster

Após aguardar o cluster ser provisionado e os recursos serem criados deveremos acessar o arquivo kubeconfig do cluster para podermos utilizá-lo através de outra máquina.

Para isso, vá até a tela de descrição do seu cluster, clicando em seu nome no menu de Clusters.

Na tela de descrição do cluster clique no Botão Access Kubeconfig:

![kubeconfig](https://raw.githubusercontent.com/wiki/solidarizesw/wiki/Infraestrutura/assets/kubecfg.png)

Será aberta uma caixa de diálogo ensinando a realizar a configuração do arquivo .kube/config.

Será necessário ter a ferramenta de linha de comando da oracle (oci) para prosseguir na configuração, para verificar se você possui a ferramenta instalada basta digitar o seguinte comando em seu terminal:

`oci -v`

Caso você não possua a ferramenta pode instala-lá através do comando:

`bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"`

Após instalar a ferramenta, realize a sua configuração com o comando:

`oci setup config`

Você deverá inserir seu Tenancy OCID (obtido clicando em Tenancy Details na aba Administration, no menu de navegação) e seu User OCID (obtido através do menu aberto clicando na imagem de perfil e em User Settings).

Após ter configurado o oci basta seguir os próximos passos mostrados na caixa de diálogo, usando os seguintes comandos:

`mkdir -p $HOME/.kube`

`oci ce cluster create-kubeconfig --cluster-id <seu cluster id> --file $HOME/.kube/config --region <sua regiao> --token-version 2.0.0`

`export KUBECONFIG=$HOME/.kube/config`

Esses comandos irão criar o diretório .kube , criar o arquivo config dentro desse diretório, e criar a variável KUBECONFIG que armazena o caminho para o arquivo. 

Lembre de colocar as suas informações de cluster id no lugar de < seu cluster id > e da sua região em < sua regiao >. 



### Autor: William Souza (solidarize-sw)

### Fontes: 

* https://docs.cloud.oracle.com/iaas/Content/ContEng/Concepts/contengpolicyconfig.htm#PolicyPrerequisitesGroups

* https://docs.cloud.oracle.com/iaas/Content/API/SDKDocs/cliinstall.htm?tocpath=Developer%20Tools%20%7CCommand%20Line%20Interface%20(CLI)%20%7C_____1

* https://docs.cloud.oracle.com/iaas/Content/API/Concepts/apisigningkey.htm#Other