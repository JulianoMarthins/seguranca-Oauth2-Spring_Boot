# 🔐 Projeto de Segurança com OAuth2

Este projeto demonstra a implementação de **segurança e controle de acesso** em uma API utilizando **OAuth2**.  
O objetivo é garantir que diferentes perfis de usuários (usuário padrão e administrador) tenham permissões distintas dentro do sistema.

---

## 🚀 Funcionalidades

- **Acesso público**
  - Qualquer usuário pode realizar pesquisas de produtos no banco de dados sem autenticação, desde que seja uma busca geral.

- **Acesso autenticado**
  - A busca de produtos por **ID** exige login no sistema.  
  - Após autenticação, tanto **usuários** quanto **administradores** podem consultar produtos por ID.

- **Controle de permissões**
  - Apenas **administradores** podem cadastrar novos produtos na API.  
  - Tentativas de cadastro feitas por usuários padrão são **negadas automaticamente**.

---

## 🛡️ Perfis de Usuário

- **Usuário padrão**
  - Pode pesquisar produtos (geral e por ID, após login).
  - Não possui permissão para cadastrar novos produtos.

- **Administrador**
  - Possui todas as permissões do usuário padrão.
  - Pode cadastrar novos produtos no banco de dados.

---

## ⚙️ Tecnologias Utilizadas

- **OAuth2** para autenticação e autorização.
- **API REST** para comunicação entre cliente e servidor.
- **Banco de dados relacional** para persistência dos produtos.
- **Controle de acesso baseado em perfis** para diferenciar permissões.

---

## 📌 Fluxo de Uso

1. Usuário acessa a API e realiza uma busca geral por produtos (sem login).
2. Para buscar por **ID**, o usuário deve se autenticar via OAuth2.
3. Após login:
   - Usuário padrão → pode consultar produtos por ID.  
   - Administrador → pode consultar produtos por ID **e** cadastrar novos produtos.
4. Caso um usuário padrão tente cadastrar produtos, a API retorna **erro de autorização**.

---

