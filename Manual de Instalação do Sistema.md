# Introdução

__EM CONSTRUÇÃO__

Aqui neste documento serão descritos os procedimentos para plena configuração e funcionamento do sistema W-Educ. Para que não existissem dúvidas quanto a sua instalação, foi criado este manual. Mesmo assim, se houver qualquer confusão ou incerteza a respeito de qualquer tema, esteja ele aqui descrito ou não, pode-se entrar em contato a qualquer momento com algum membro da organização Natalnet, com algum dos desenvolvedores ou qualquer outro membro da comunidade. Para que este material seja constantemente melhorado e os questionamentos sobre a instalação e configuração do sistema possam ser ao máximo elucidados, solicitamos o seu _feedback_.

# Índice

1. Utilização do Ubuntu Linux 14.04 LTS
2. Instalando e configurando o Java Development Kit
3. Instalando e configurando o _framework_ Groovy on Grails
4. Instalando e configurando o banco de dados MySQL
5. Executando o sistema em um ambiente de desenvolvimento local
6. Realizando o _deploy_ da aplicação em um ambiente de produção

# Utilização do Ubuntu Linux 14.04 LTS

Por se tratar de um projeto de software livre, desejamos que o máximo de material necessário para a instalação, configuração e pleno funcionamento do mesmo seja igualmente _free-software_ ou _open-source_. Escolhemos então o sistema operacional Linux para utilizar nas instalação do projeto W-Educ. Mais precisamente a distribuição Ubuntu, mantida pela Canonical Ltd. e a Fundação Ubuntu. [informações sobre o _marketshare_ aqui].

[informações sobre a versão de suporte extendido aqui]

# Instalando e configurando o Java Development Kit

O Grails é um _framework_ feito para a linguagem de programação Groovy. Apesar de não ser exatamente Java - mesmo apresentando diversas semelhanças - a linguagem é executada na Máquina Virtual Java. Para isso, deveremos instalar um kit de desenvolvimento atual da plataforma, compatível com o Java 8.

## Download

O Java Development Kit está disponível para download no site oficial da Oracle [clicando aqui](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

Certifique-se de escolher a versão correta para o seu sistema operacional, nesse caso, vamos realizar o download do pacote _.tar.gz_ para Linux.

Atente também para a arquitetura alvo. No nosso caso, a máquina e o Ubuntu Linux instalado estão operando com um processador de 64 bits, então o arquivo baixado foi o relativo à arquitetura x64. Caso seu processador e/ou seu sistema seja de 32 bits, realize o download para a arquitetura x86.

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
CREATE USER 'weduc'@'%' IDENTIFIED BY 'r]:{-(3C1;k/Y5N';
SET PASSWORD FOR weduc = PASSWORD('r]:{-(3C1;k/Y5N');
```

Assim foi criado o usuário __weduc__ identificado pela senha __r]:{-(3C1;k/Y5N__. A senha foi gerada através [deste site](https://strongpasswordgenerator.com/). Por questões de segurança, recomendamos que uma nova senha seja gerada para sua própria instalação.

## Fornecendo privilégios

Além de um usuário próprio do sistema no banco de dados, é preciso que alguns privilégios sejam fornecidos. 

__ATENÇÃO:__ esse tópico precisa ser editado. É possível que os privilégios cadastrados da maneira aqui descrita apresentem um nível de segurança insuficiente para aplicações em nível de produção. Se você está utilizando o sistema em um ambiente de desenvolvimento, poderá prosseguir, caso contrário, realize modificações no comando SQL ou aguarde uma revisão desse manual.

O comando SQL para o fornecimento desses privilégios é o seguinte:

```SQL
GRANT ALL PRIVILEGES ON weduc.* TO 'weduc'@'%' WITH GRANT OPTION;
```

Para certificar-se de que os privilégios foram corretamnte cadastrados e recarregados no sistema, vamos executar mais um comando SQL:

```SQL
FLUSH PRIVILEGES;
```
