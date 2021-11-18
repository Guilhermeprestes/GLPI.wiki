# Implementação do sistema de HelpDesk GLPI

## Requisitos 
1 Servidor para Banco de dados
1 Servidor para GLPI

- Neste caso estamos utilizando um servidor com UBUNTU SERVER

## Banco de dados

Dentro da console do MySQL, vamos criar o banco de dados com o nome glpi, um
usuário e a senha, com permissão para acessar seu próprio banco:

```bash
mysql> create database glpi character set utf8 collate utf8_bin;
mysql> create user glpi@ip identified by 'glpipw';
mysql> grant all privileges on glpi.* to glpi@ip;
mysql> quit;
```



