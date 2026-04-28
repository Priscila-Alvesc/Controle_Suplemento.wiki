# Controle de Suplemento

## Visão Geral
Este repositório contém o backend da aplicação de controle de estoque de suplementos.

O objetivo inicial do sistema é permitir que usuários autenticados realizem a retirada de doses de suplemento, respeitando as regras de negócio definidas para autenticação, limite diário de consumo e controle de estoque.

## Escopo Projeto
Entregar uma API backend simples que permita:

- cadastro de usuários
- autenticação de usuários
- controle do estoque atual
- consulta da quantidade de doses disponíveis
- retirada de 1 dose por vez
- desconto de 100 gramas por dose
- limite de 4 doses por usuário por dia
- validação de estoque suficiente
- registro das retiradas para controle diário


# User Stories - Backend de Controle de Estoque de Suplementos

## US01: Cadastro de usuário
**Como** usuário da aplicação  
**Quero** realizar meu cadastro no sistema  
**Para** obter acesso às funcionalidades disponíveis no backend

### Critérios de aceitação
- Dado que o usuário informe corretamente os dados obrigatórios de cadastro, quando a solicitação for enviada, então o sistema deve criar o usuário com sucesso.
- Dado que o cadastro seja concluído com sucesso, quando a operação for finalizada, então o sistema deve retornar os dados principais do usuário cadastrado.
- Dado que existam campos obrigatórios não informados ou inválidos, quando a solicitação for processada, então o sistema deve rejeitar a operação informando inconsistência nos dados de entrada.

## US02: Autenticação de usuário
**Como** usuário cadastrado  
**Quero** me autenticar no sistema  
**Para** acessar os recursos protegidos da aplicação

### Critérios de aceitação
- Dado que o usuário informe credenciais válidas, quando realizar o login, então o sistema deve autenticar a solicitação com sucesso.
- Dado que a autenticação seja concluída com sucesso, quando o login for processado, então o sistema deve retornar um token JWT válido.
- Dado que o usuário informe credenciais inválidas, quando tentar se autenticar, então o sistema deve rejeitar a operação com mensagem apropriada.

## US03: Prevenção de cadastro duplicado
**Como** sistema  
**Quero** impedir a criação de usuários duplicados  
**Para** preservar a integridade e a consistência da base cadastral

### Critérios de aceitação
- Dado que já exista um usuário cadastrado com o mesmo e-mail, quando um novo cadastro for solicitado, então o sistema deve rejeitar a operação.
- Dado que seja identificada duplicidade no cadastro, quando a validação for executada, então o sistema deve retornar mensagem clara informando que o usuário já se encontra registrado.
- Dado que o e-mail informado ainda não exista na base, quando a solicitação for processada, então o cadastro deve ser permitido.

---

# Épico 2: Consulta de Disponibilidade em Estoque

## US04: Consulta de doses disponíveis
**Como** usuário autenticado  
**Quero** consultar a quantidade de doses disponíveis em estoque  
**Para** verificar se há disponibilidade para retirada

### Critérios de aceitação
- Dado que o usuário esteja autenticado, quando solicitar a consulta do estoque, então o sistema deve retornar a quantidade de doses disponíveis.
- Dado que o cálculo de doses dependa do estoque atual, quando a consulta for realizada, então o sistema deve apresentar a disponibilidade com base no saldo atualizado.
- Dado que o usuário não esteja autenticado, quando tentar consultar a disponibilidade em estoque, então o sistema deve negar o acesso ao recurso.

## US05: Cálculo de doses com base no estoque disponível
**Como** sistema  
**Quero** calcular a quantidade de doses a partir do estoque total disponível  
**Para** garantir que a informação apresentada ao usuário reflita corretamente a regra de negócio

### Critérios de aceitação
- Dado que cada dose corresponda a 100 gramas, quando o sistema calcular a quantidade de doses disponíveis, então deve considerar essa proporção como referência.
- Dado que o estoque seja alterado em razão de uma retirada, quando uma nova consulta for realizada, então o sistema deve retornar a quantidade de doses com base no saldo remanescente.
- Dado que o estoque esteja zerado ou abaixo da quantidade mínima necessária para uma dose, quando o cálculo for executado, então o sistema deve retornar indisponibilidade de doses.

---

# Épico 3: Retirada Controlada de Suplemento

## US06: Retirada unitária de dose
**Como** usuário autenticado  
**Quero** retirar uma dose por solicitação  
**Para** consumir o suplemento de acordo com a política definida pelo sistema

### Critérios de aceitação
- Dado que o usuário esteja autenticado e dentro das regras de uso, quando solicitar a retirada, então o sistema deve permitir apenas 1 dose por operação.
- Dado que o usuário tente retirar quantidade inferior a 1 dose por solicitação, então o sistema deve rejeitar a requisição, pois a dose mínima de retirada é 1 unidade por vez.
- Dado que o usuário tente retirar quantidade superior a 1 dose na mesma solicitação, quando a operação for validada, então o sistema deve rejeitar a requisição.
- Dado que a retirada seja concluída com sucesso, quando a operação for finalizada, então o estoque deve ser atualizado conforme a quantidade retirada.

## US07: Limite diário de retirada por usuário
**Como** sistema  
**Quero** limitar a retirada a no máximo 4 doses por usuário ao dia  
**Para** controlar o consumo individual e garantir aderência à regra de negócio

### Critérios de aceitação
- Dado que o usuário tenha retirado menos de 4 doses no dia corrente, quando solicitar nova retirada, então o sistema deve permitir a operação.
- Dado que o usuário já tenha atingido o limite de 4 doses no dia, quando solicitar nova retirada, então o sistema deve rejeitar a operação.
- Dado que o controle seja realizado por data, quando um novo dia se iniciar, então o sistema deve considerar apenas as retiradas registradas na nova data para fins de validação.

## US08: Bloqueio de retirada por insuficiência de estoque
**Como** sistema  
**Quero** impedir a retirada de dose quando não houver estoque suficiente  
**Para** evitar inconsistência no saldo e garantir a confiabilidade da operação

### Critérios de aceitação
- Dado que o estoque disponível seja inferior a 100 gramas, quando o usuário solicitar uma retirada, então o sistema deve rejeitar a operação.
- Dado que não exista saldo suficiente para atender à solicitação, quando a validação for executada, então o sistema deve retornar mensagem apropriada informando indisponibilidade de estoque.
- Dado que exista saldo suficiente, quando a operação for solicitada, então a retirada deve seguir normalmente.

## US09: Registro das retiradas para controle diário
**Como** sistema  
**Quero** registrar cada retirada realizada por usuário  
**Para** viabilizar o controle do limite diário de consumo

### Critérios de aceitação
- Dado que uma retirada seja concluída com sucesso, quando o sistema persistir a operação, então deve registrar o identificador do usuário, a data da retirada e a quantidade consumida.
- Dado que uma nova solicitação de retirada seja recebida, quando o sistema validar o limite diário, então deve considerar os registros existentes do usuário na data corrente.
- Dado que seja necessário consultar o histórico do dia para fins de validação, quando o processamento ocorrer, então os registros devem estar disponíveis de forma consistente.


