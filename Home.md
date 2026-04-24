Este repositório contém uma **suíte completa de testes automatizados** para uma API REST, desenvolvida com foco em qualidade, manutenibilidade e boas práticas de teste de software. Utilizamos **JavaScript**, **Mocha**, **Supertest** e **Chai** para garantir que todos os endpoints estejam funcionando corretamente.
---
 Stack Tecnológico

- **JavaScript (Node.js)** - Linguagem principal
- **Mocha** - Framework de testes para JavaScript
- **Supertest** - Biblioteca para testes de HTTP
- **Chai** - Biblioteca de assertions
---

### Estrutura do Projeto
```
test/
├── fixtures/          # Dados isolados para testes
├── login/            # Testes do endpoint POST /api/login
├── users/            # Testes do endpoint /api/users
├── products/         # Testes do endpoint /api/products
└── ...
```