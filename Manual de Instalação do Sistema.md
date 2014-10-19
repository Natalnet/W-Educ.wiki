# Introdução

__EM CONSTRUÇÃO__

Aqui neste documento serão descritos os procedimentos para plena configuração e funcionamento do sistema W-Educ. Para que não existissem dúvidas quanto a sua instalação, foi criado este manual. Mesmo assim, se houver qualquer confusão ou incerteza a respeito de qualquer tema, esteja ele aqui descrito ou não, pode-se entrar em contato a qualquer momento com algum membro da organização Natalnet, com algum dos desenvolvedores ou qualquer outro membro da comunidade. Para que este material seja constantemente melhorado e os questionamentos sobre a instalação e configuração do sistema possam ser ao máximo elucidados, solicitamos o seu _feedback_.

# Índice

1. [Utilização do Ubuntu Linux LTS](#utilização-do-ubuntu-linux-lts)
2. [Instalando e configurando o Java Development Kit](#instalando-e-configurando-o-java-development-kit)
3. [Instalando e configurando o _framework_ Groovy on Grails](#instalando-e-configurando-o-framework-groovy-on-grails)
4. [Instalando e configurando o banco de dados MySQL](#instalando-e-configurando-o-banco-de-dados-mysql)
5. [Instalando o Git e obtendo o código-fonte atualizado](#instalando-o-git-e-obtendo-o-código-fonte-atualizado)
6. [Executando o sistema em um ambiente de desenvolvimento local](#executando-o-sistema-em-um-ambiente-de-desenvolvimento-local)
7. [Realizando o _deploy_ da aplicação em um ambiente de produção](#realizando-o-deploy-da-aplicação-em-um-ambiente-de-produção)

# Utilização do Ubuntu Linux LTS

Por se tratar de um projeto de software livre, desejamos que o máximo de material necessário para a instalação, configuração e pleno funcionamento do mesmo seja igualmente _free-software_ ou _open-source_. Escolhemos então o sistema operacional Linux para utilizar nas instalação do projeto W-Educ. Mais precisamente a distribuição Ubuntu, mantida pela Canonical Ltd. e a Fundação Ubuntu. [8.4% de todos os websites usam Ubuntu como servidor](http://w3techs.com/technologies/details/os-ubuntu/all/all), além disso, a distribuição é de fácil utilização, é baseada no Debian e possui uma comunidade extensa, útil e mobilizada.

LTS significa _Long Term Support_, ou em uma tradução livre, Suporte Estendido. A Canonical Ltd. se compromete a entregar diversas atualizações do sistema e principalmente atualizações de performance e segurança durante um período de até cinco anos, permitindo que a manutenção dos servidores seja adiada e seus intervalos sejam um pouco mais espaçados, garantindo, no entanto, a segurança do sistema.

# Instalando e configurando o Java Development Kit

O Grails é um _framework_ feito para a linguagem de programação Groovy. Apesar de não ser exatamente Java - mesmo apresentando diversas semelhanças - a linguagem é executada na Máquina Virtual Java. Para isso, deveremos instalar um kit de desenvolvimento atual da plataforma, compatível com o Java 8.

## Download

O Java Development Kit está disponível para download no site oficial da Oracle [clicando aqui](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

Certifique-se de escolher a versão correta para o seu sistema operacional, nesse caso, vamos realizar o download do pacote _.tar.gz_ para Linux.

Atente também para a arquitetura alvo. No nosso caso, a máquina e o Ubuntu Linux instalado estão operando com um processador de 64 bits, então o arquivo baixado foi o relativo à arquitetura x64. Caso seu processador e/ou seu sistema seja de 32 bits, realize o download para a arquitetura x86.

### Nota

Ao realizar o download via linha de comando com o comando _wget_, por exemplo, pode ser que seja carregada uma página HTML ao invés do arquivo compactado em si. Para corrigir isso, adicione os seguinte parâmetros ao comando, como no exemplo a seguir:

```
$ wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u25-b17/jdk-8u25-linux-x64.tar.gz
```

## Instalação

### Descompactando o arquivo

Primeiramente descompacte o arquivo _.tar.gz_ baixado. Em um terminal, abra o caminho onde o arquivo foi salvo e execute o seguinte comando:

`$ tar -xvf jdk-8u20-linux-x64.tar.gz`

Altere o nome do arquivo, caso seja necessário.

### Movendo os arquivos extraídos

Depois disso, copie ou mova a pasta extraída para o caminho _/usr/java/_. Isso pode ser feito com um dos seguintes comandos:

`$ sudo cp -R java-jdk-1.8.0_20/ /usr/java/java-jdk-1.8.0_20/`

ou

`$ sudo mv java-jdk-1.8.0_20/ /usr/java/java-jdk-1.8.0_20/`

### Adicionando "o caminho de casa"

É preciso adicionar a variável de ambiente _JAVA_HOME_ ao _PATH_ do sistema, para que ele saiba onde encontrar o Java e possa executar corretamente as aplicações que dependem dele. Para isso, vamos editar ou criar um arquivo chamado _.bashrc_ na raíz da pasta _home_ do usuário, que pode ser acessada através do comando `$ cd ~`.

Abra o arquivo com seu editor de texto favorito ou com o fornecido por padrão junto ao Ubuntu 14.04 LTS, como no comando a seguir:

`$ sudo nano .bashrc`

Adicione o seguinte conteúdo ao final do arquivo:

```
export JAVA_HOME="/usr/java/jdk1.8.0_20"
export PATH=$PATH:$JAVA_HOME/bin
```

Salve com o atalho de teclado _CTRL + O_ e saia do editor com _CTRL + X_.

### Verificando a instalação

Feche todos os terminais abertos e depois abra novamente um. Execute o seguinte comando para verificar se o Java foi instalado corretamente:

`$ java -version`

Informações sobre a versão instalada deverão aparecer na tela. Algo como:

```
java version "1.8.0_20"
Java(TM) SE Runtime Environment (build 1.8.0_20-b26)
Java HotSpot(TM) 64-Bit Server VM (build 25.20-b23, mixed mode)
```

# Instalando e configurando o _framework_ Groovy on Grails

[Groovy](http://pt.wikipedia.org/wiki/Groovy) é uma linguagem de programação orientada a objetos compilada dinamicamente para [bytecode Java](http://pt.wikipedia.org/wiki/Bytecode_Java).

Ela surgiu como uma alternativa à linguagem Java, muito semelhante a linguagens interpretadas ou _scripts_ como Python e Ruby. Além de apresentar características ausentes na Java como sintaxe estática e dinâmica; sintaxe nativa para listas, mapas, vetores e expressões regulares; closures e sobrecarga de operadoes, Groovy é compatível com bibliotecas e outros códigos Java, pois é executado junto a eles numa Máquina Virtual Java.

Já o Grails (ou [Groovy on Grails](http://pt.wikipedia.org/wiki/Grails)) é um _framework_ voltado para o desenvolvimento de aplicações web de arquitetura [MVC (_Model View Controller_)](http://pt.wikipedia.org/wiki/MVC) e inspirado no [Ruby on Rails](http://pt.wikipedia.org/wiki/Ruby_on_Rails), que é executado sobre a plataforma Java. Alguns benefícios em sua utilização incluem suporte a bibliotecas, código legado e comunidade de desenvolvimento Java. Sua interface de banco de dados é também baseada em domínios, quando no Rails ela é baseada em modelos.

Tecnologias sólidas do Java Enterprise como Spring e Hibernate estão presentes no _core_ do Grails, oferecendo confiança e robustez ao desenvolvedor.

Um dos motivos da utilização do Groovy on Grails no projeto W-Educ foi a facilidade de integração e reaproveitamento do código da última versão do compilador da linguagem R-Educ, escrito em Java.

## Instalando o Groovy enVironment Manager

O GVM é um software criado para instalar e gerenciar versões paralelas de kits de desenvolvimento em sistemas baseados em Unix. Para instalar, basta executar em um terminal a seguinte linha:

`$ curl -s get.gvmtool.net | bash`

Pode ser necessário fechar todos os terminais abertos e depois abrir uma nova janela dele para que a instalação passe a funcionar.

## Instalando a linguagem Groovy

Com o GVM instalado, é hora de instalar a linguagem Groovy.

`$ gvm install groovy`

## Instalando o _framework_ Grails

Instalar o Grails é uma tarefa fácil e ocorre de maneira semelhante à anterior. Vamos instalar a versão 2.4.3, que é a utilizada atualmente pelo projeto.

`$ gvm install grails 2.4.3`

Agora vamos especificar que é essa a versão que iremos utilizar por padrão:

`$ gvm default grails 2.4.3`

Se quiser alterar a versão do Grails apenas para a execução atual do Shell, execute o seguinte comando:

`$ gvm use grails 2.4.3`

# Instalando e configurando o banco de dados MySQL

O banco de dados escolhido para a utilização no sistema foi o MySQL 5.6 em sua versão comunitária e gratuita, por ele ser de fácil instalação no Ubuntu Linux versão 14.04, que é bastante atual e conta com suporte estendido (LTS) por mais 5 anos.

## Instalando o MySQL 5.6 no Ubuntu

Num terminal, digite os seguintes comandos:

```
$ sudo apt-get update
$ sudo apt-get install mysql-server-5.6
```

Durante a instalação, você será requisitado a cadastrar uma senha para o usuário _root_ do seu banco de dados. Realize uma boa escolha e mantenha essa senha segura.

## Testando a instalação do MySQL 5.6

Novamente em um terminal, execute o MySQL repassando os parêmetros _-u_ e _-p_, que representam _user_ e _password_:

`$ mysql -u root -p`

Entre com a sua senha e verifique se tudo ocorreu bem. Uma tela semelhante deverá ser exibida:

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 45
Server version: 5.6.19-0ubuntu0.14.04.1 (Ubuntu)

Copyright (c) 2000, 2014, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

## Criando o _schema_

Nosso sistema precisará de um _schema_ para funcionar. Vulgarmente conhecido como "banco", pode ser criado, acessando através de um terminal e com a utilização de senha, o servidor MySQL, exatamente como feito no tópico anterior:

`$ mysql -u root -p`

Após entrar com sucesso no servidor, execute o seguinte comando SQL:

```SQL
CREATE SCHEMA weduc;
```

Para verificar, execute o seguinte comando SQL:

```SQL
SHOW DATABASES;
```

Algo semelhante a isto deverá ser exibido:

```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| weduc              |
+--------------------+
```

## Criando um usuário

Apenas com o usuário _root_ do banco de dados e possível realizar qualquer operação em qualquer _schema_ cadastrado, mas isso é uma prática extremamente insegura e não recomendada. Para acessar o banco de dados de forma adequada, o sistema deve ter seu próprio nome de usuário. Vamos criar um usuário, ainda no MySQL, com os seguintes comando SQL:

```SQL
CREATE USER 'weduc'@'localhost';
SET PASSWORD FOR 'weduc'@'localhost' = PASSWORD('r]:{-(3C1;k/Y5N');
```

Assim foi criado o usuário __weduc__ identificado pela senha __r]:{-(3C1;k/Y5N__. A senha foi gerada através [deste site](https://strongpasswordgenerator.com/). Por questões de segurança, recomendamos que uma nova senha seja gerada para sua própria instalação.

## Fornecendo privilégios

Além de um usuário próprio do sistema no banco de dados, é preciso que alguns privilégios sejam fornecidos. 

O comando SQL para o fornecimento desses privilégios é o seguinte:

```SQL
GRANT ALL PRIVILEGES ON weduc.* TO 'weduc'@'localhost' WITH GRANT OPTION;
```

Para certificar-se de que os privilégios foram corretamnte cadastrados e recarregados no sistema, vamos executar mais um comando SQL:

```SQL
FLUSH PRIVILEGES;
```

# Instalando o Git e obtendo o código-fonte atualizado

Todo o código-fonte do sistema é gerido pelo Git, um sistema de controle e versionamento de código-fonte descentralizado, e está armazenado no GitHub. Você pode fazer o download de um arquivo compactado com a extensão _.zip_ com todo o projeto, mas o ideal é que se utilize esse sistema de gerenciamento de código, para que se facilite a instalação, atualização e manutenção do projeto.

## Instalação

A instalação é simples e possui apenas um comando

```
$ sudo apt-get install git
```

## Obtenção do código-fonte

Agora, escolha uma pasta para iniciar o projeto W-Educ em seu computador. Utilizarei neste exemplo a _home_ do usuário, que pode ser representada pelo caminho _/~_. Nessa pasta, execute os seguintes comandos:

```
$ git clone https://github.com/Natalnet/W-Educ.git
```

Uma pasta com o nome do projeto deverá ter sido criada e todos os arquivos relativos a ele e presentes no repositório devem ser baixados e salvos dentro dela.

# Executando o sistema em um ambiente de desenvolvimento local

Depois de executar os passos anteriores, você deve ter um ambiente de desenvolvimento completo com o Java, Groovy, Grails, MySQL e Git instalados. Agora, para executar o sistema em seu computador, entre na pasta do projeto e execute o seguite comando:

```
$ grails -reloading run-app
```

Uma nova instância do Groovy on Grails deverá ser executada e dentro de alguns instantes o sistema deverá estar disponível no seguinte endereço: [http://localhost:8080/weduc/](http://localhost:8080/weduc/).

__NOTAS:__ 1) O Grails compila o código-fonte Groovy para _bytecode_. Na primeira execução, todos eles são compilados. Depois, apenas os arquivos que sofreram alterações precisam ser compilados novamente. 2) O parâmetro _-reloading_ serve para recompilar automaticamente o código-fonte alterado sem que seja preciso reiniciar o servidor. Ideal em um ambiente de desenvolvimento.

# Realizando o _deploy_ da aplicação em um ambiente de produção

Para preparar o projeto para _deploy_ em ambiente de produção, basta entrar em sua pasta e executar o seguinte comando:

```
$ grails war
```

Todo o código-fonte será compilado e junto com os _assets_ da aplicação serão armazenados em um arquivo _.war_. Esse arquivo é salvo na pasta _target/_, que fica dentro da pasta raiz do projeto. Com ele poderemos realizar o _deploy_ da aplicação.

O processo de _deploy_ pode variar entre os servidores disponíveis no mercado. Utilizaremos neste exemplo o servidor Apache Tomcat.

## Instalando o Apache Tomcat

### Download
### Instalação

## Realizando o _deploy_ do arquivo _.war_

Entre na pasta em que foi salvo o arquivo _.war_. É a pasta _target/_ que fica na pasta raiz do projeto. Lá, execute o seguinte comando:

```
$ sudo cp *.war /var/lib/tomcat7/webapps/
```

Depois de alguns instantes o servidor deverá estar executando a versão atualizada do projeto. Caso isso não aconteça, pode ser necessário reinicializar o serviço:

```
$ sudo service tomcat7 restart
```

## Criando um _proxy_ reverso

### Instalando o Apache

Instalar o Apache é muito simples. Com apenas um comando isso é possível:

```
$ sudo apt-get install apache2
```

### Configurando um _proxy_ reverso

Depois de instalar o Apache, vamos configura-lo para redirecionar o usuário automaticamente para o sistema W-Educ de forma transparente. Em outras palavras, ao acessar [http://site.com/](http://site.com/) será como se o usuário estivesse acessando [http://site.com:8080/weduc/](http://site.com:8080/weduc/).