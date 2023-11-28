# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade organizar o sistema de posse e entrega das chaves, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software, que possui como cliente principal os servidores do Ifpi Campus Angical.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Usos
![Diagrama sem nome drawio](https://github.com/carolsoares7/aps/assets/144709511/a5db25c6-6733-4ca2-a260-ecfd29a9a720)

# 2.1 Atores de Casos de Uso

|Ator|Descrição|
|----|---------|
|Coordenador|O Coordenador irá autorizar a chave |
|Professor|O Professor recebe a chave do coordenador e entrega ao usuário |
|Usuário|O Usuário pesquisa a chave; transfere e cadastra a posse da chave |
|Vigilante|O Vigilante notifica as entregas atrasadas e cadastra a posse da chave |

# 3. Visão Lógica
## 3.1 Classe
![diagrama](https://github.com/carolsoares7/aps/assets/144709511/c4222a92-87c5-42b4-8b6a-a070f7536dc9)


## 3.2 Colaboração entre classes
- O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

## 3.2.1 Cartão CRC

![classeposse2](https://github.com/carolsoares7/aps/assets/144709511/e42e95dd-869a-4275-b2f8-06f5dc9b3e16)

## 3.2.2 Lógica das Responsabilidades

Classe: Posse

Responsabilidade: cadastrar() - Cadastrar a posse de uma chave para um usuário.

-Criar um objeto usuário com os dados recebidos.

-Criar um objeto chave com os dados recebidos.

-Verificar se o usuário e chave existem.

-Verificar se a chave está disponível para uma nova posse.

-Verificar se o usuário tem autorização para receber a posse da chave.

Responsabilidade: getCooordenador() - listar as chaves não devolvidas.

-verificar posses sem data de devolução.

-listar os dados do usuário e da chave.

Responsabilidade: retirar() -


