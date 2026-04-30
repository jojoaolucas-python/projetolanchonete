# 🍔 Sistema de Pedidos - Lanchonete Escolar

<p align="center">
  <img src="https://img.shields.io/badge/Django-Framework-green?style=for-the-badge&logo=django">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/Status-Em%20Desenvolvimento-orange?style=for-the-badge">
</p>

---

## ✨ Sobre o Projeto

Este projeto é um sistema web desenvolvido para gerenciar pedidos de uma **lanchonete escolar**, proporcionando uma experiência simples, rápida e eficiente tanto para os alunos quanto para a administração.

A aplicação foi construída utilizando **Django**, com foco em organização, escalabilidade e clareza no código.

> ⚠️ Este projeto **não utiliza banco de dados SQL nem APIs externas**, sendo ideal para fins educacionais, prototipagem e aprendizado da estrutura do Django.

---

## 🚀 Funcionalidades

* 🛒 Realizar pedidos de forma simples
* 📋 Visualizar o cardápio da lanchonete
* 🍕 Gerenciamento de produtos
* 📦 Controle de pedidos
* 🏠 Página inicial intuitiva

---

## 🧩 Estrutura do Projeto

O sistema está organizado em múltiplos aplicativos Django para melhor separação de responsabilidades:

```
📦 lanchonete/
 ┣ 📂 pedidos/      # Lógica de criação e gerenciamento de pedidos
 ┣ 📂 cardapio/     # Exibição e organização do cardápio
 ┣ 📂 produtos/     # Cadastro e manipulação de produtos
 ┣ 📂 home/         # Página inicial e navegação principal
 ┗ 📜 manage.py
```

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.x**
* **Django**
* HTML5 + CSS3
* Estrutura modular baseada em apps

---

## ⚙️ Como Executar o Projeto

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/seu-repositorio.git

# Acesse o diretório
cd seu-repositorio

# Crie um ambiente virtual
python -m venv venv

# Ative o ambiente virtual
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# Instale as dependências
pip install django

# Execute o servidor
python manage.py runserver
```

Acesse em:

```
http://127.0.0.1:8000/
```

---

## 🎯 Objetivo do Projeto

Este projeto tem como objetivo:

* Praticar desenvolvimento com Django
* Aplicar conceitos de modularização com apps
* Simular um sistema real de pedidos
* Criar uma base sólida para futuras evoluções (como integração com banco de dados)

---

## 📌 Diferenciais

* Arquitetura limpa e organizada
* Separação clara de responsabilidades
* Fácil manutenção e expansão
* Ideal para aprendizado e demonstração

---

## 🔮 Possíveis Melhorias Futuras

* Integração com banco de dados (SQLite/PostgreSQL)
* Sistema de autenticação de usuários
* Painel administrativo personalizado
* Integração com APIs de pagamento
* Responsividade completa para mobile

---

## 👨‍💻 Autor

Desenvolvido com dedicação por **[Seu Nome]**

---

## ⭐ Contribuição

Sinta-se à vontade para contribuir com melhorias, sugestões ou novas funcionalidades.

---

<p align="center">
  Feito com 💙 usando Django
</p>
