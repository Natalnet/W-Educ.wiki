# Introdução

__EM CONSTRUÇÃO__

Aqui neste documento, serão descritos os procedimentos para plena configuração do sistema W-Educ para que não existam dúvidas quanto a sua instalação. Se houver qualquer dúvida, pode-se entrar em contato com a organização Natalnet, com algum dos desenvolvedores ou qualquer outro membro da comunidade, pra que este material possa ser constantemente melhorado e os questionamentos sobre a instalação e configuração do sistema possam ser plenamente elucidados.

# Índice

1. Instalando e configurando o Java Development Kit
2. Instalando e configurando o _framework_ Groovy on Grails
3. Instalando e configurando o banco de dados MySQL
4. Executando o sistema em um ambiente de desenvolvimento local
5. Realizando o _deploy_ da aplicação em um ambiente de produção

# Instalando e configurando o Java Development Kit

O Grails é um _framework_ feito para a linguagem de programação Groovy. Apesar de não ser exatamente Java - mesmo apresentand diversas semelhanças - a linguagem é executada na Máquina Virtual Java. Para isso, deveremos instalar um kit de desenvolvimento atual da plataforma, compatível com o Java 8.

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
