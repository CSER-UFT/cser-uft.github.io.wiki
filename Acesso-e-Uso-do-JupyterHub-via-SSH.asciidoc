= Acesso e Uso do JupyterHub via SSH
:author:
:revdate: 2026-02-04
:toc: left
:toclevels: 3
:icons: font
:source-highlighter: rouge

== Introdução

Este tutorial descreve o passo a passo para acessar e utilizar o *JupyterHub* por meio de uma conexão *SSH*.
Esse método é utilizado quando o JupyterHub está instalado em um servidor remoto e o acesso é feito de forma
segura por meio de *túnel SSH*.

Neste ambiente, os servidores já estão previamente configurados para acesso SSH e são identificados como:

* `sarue`
* `calango`

Ao final deste guia, você será capaz de:

* Conectar-se a um servidor remoto via SSH
* Criar um túnel SSH para acesso ao JupyterHub
* Acessar o JupyterHub pelo navegador local
* Encerrar a sessão corretamente

== Pré-requisitos

Antes de começar, certifique-se de que você possui:

* Um usuário válido no servidor (`<usuario>`)
* Acesso SSH aos servidores `sarue` ou `calango`
* Um terminal (Linux/macOS) ou PowerShell/WSL (Windows)
* Um navegador web atualizado
* JupyterHub em execução no servidor

== Conectando ao Servidor via SSH

Abra um terminal no seu computador local e execute um dos comandos abaixo,
dependendo do servidor a ser utilizado.

=== Servidor sarue

[source,bash]
----
ssh <usuario>@sarue
----

=== Servidor calango

[source,bash]
----
ssh <usuario>@calango
----

Caso o servidor utilize uma porta SSH diferente da padrão (22), utilize:

[source,bash]
----
ssh -p <porta> <usuario>@sarue
----

Se for necessário autenticar com chave privada:

[source,bash]
----
ssh -i ~/.ssh/minha_chave.pem <usuario>@calango
----

Após a autenticação, você estará conectado ao servidor remoto.

== Verificando o Serviço do JupyterHub

No servidor remoto, é possível verificar se o JupyterHub está ativo utilizando:

[source,bash]
----
systemctl status jupyterhub
----

Ou, alternativamente:

[source,bash]
----
ps aux | grep jupyterhub
----

Normalmente, o JupyterHub executa em uma porta local, como `8000`.

== Criando um Túnel SSH

Para acessar o JupyterHub a partir do seu computador local, é necessário criar um *túnel SSH*.

No **terminal local**, execute:

[source,bash]
----
ssh -N -L 8000:localhost:8000 <usuario>@sarue
----

Ou, caso esteja utilizando o servidor `calango`:

[source,bash]
----
ssh -N -L 8000:localhost:8000 <usuario>@calango
----

Onde:

* `8000` (primeiro valor) é a porta local no seu computador
* `localhost:8000` corresponde ao endereço e porta do JupyterHub no servidor

Se desejar utilizar outra porta local:

[source,bash]
----
ssh -N -L 8888:localhost:8000 <usuario>@sarue
----

== Acessando o JupyterHub no Navegador

Com o túnel SSH ativo, abra um navegador web no seu computador local e acesse:

----
http://localhost:8000
----

Ou, caso tenha utilizado outra porta local:

----
http://localhost:8888
----

A tela de login do JupyterHub será exibida.

== Login no JupyterHub

Utilize suas credenciais do servidor para autenticação.
Após o login, você terá acesso ao ambiente JupyterHub, podendo:

* Criar e executar notebooks Jupyter
* Utilizar linguagens como Python, Julia ou R
* Gerenciar arquivos e diretórios
* Abrir terminais diretamente pelo navegador

== Encerrando a Sessão

Para finalizar corretamente o uso:

. Efetue *logout* no JupyterHub pelo navegador
. Retorne ao terminal onde o túnel SSH está ativo
. Encerre o túnel pressionando `Ctrl + C`

Caso esteja conectado ao servidor remoto, finalize a sessão com:

[source,bash]
----
exit
----

== Problemas Comuns

=== Porta local já em uso

Caso a porta local esteja ocupada, utilize outra porta:

[source,bash]
----
ssh -N -L 9000:localhost:8000 <usuario>@calango
----

=== Conexão recusada

Verifique se:

* O JupyterHub está em execução no servidor
* A porta configurada está correta
* O túnel SSH está ativo

=== Conexão lenta

A performance pode ser impactada por redes instáveis. Prefira conexões cabeadas
ou redes institucionais.

Em caso de dúvidas, procure o administrador do sistema ou o responsável pelo laboratório.
