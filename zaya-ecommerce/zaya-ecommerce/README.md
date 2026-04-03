# Zaya Distribuição — E-commerce

> Sistema de pedidos online para atacado e varejo com envio automático via WhatsApp.

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat&logo=vite&logoColor=white)
![CSS Modules](https://img.shields.io/badge/CSS-Modules-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## 📋 Sobre o projeto

A **Zaya Distribuição** é uma empresa do grupo MultCoisas com 20 anos de atuação no mercado de utilidades em geral, atuando tanto no atacado quanto no varejo.

Este projeto nasceu de uma necessidade real: centralizar e agilizar o processo de pedidos, que antes era feito por ligação ou WhatsApp manual. Com o sistema, o cliente monta o próprio pedido online e o vendedor já recebe tudo formatado — pronto para separar e faturar.

---

## 🖥️ Preview

### Desktop

![Preview Desktop](docs/screenshots/desktop.png)

### Tablet

![Preview Tablet](docs/screenshots/tablet.png)

### Mobile

![Preview Mobile](docs/screenshots/mobile.png)

---

## ✨ Funcionalidades

### 🛍️ Loja

- Catálogo completo com busca por nome e filtro por categoria
- Preço **varejo** e **atacado** exibidos por produto
- Preço atacado ativado automaticamente pela quantidade mínima de cada produto
- Carrinho deslizante com controle de quantidade e cálculo automático de totais
- Layout totalmente responsivo — mobile, tablet e desktop

### 📱 Pedidos via WhatsApp

- Identificação do cliente por CPF ou CNPJ
- Clientes já cadastrados têm nome preenchido automaticamente
- Seleção do vendedor responsável (cada um com seu WhatsApp individual)
- Pedido formatado enviado diretamente para o WhatsApp do vendedor
- Campo de observações livre (pagamento, endereço, etc.)

### ⚙️ Painel Administrativo

- **Dashboard** com resumo geral: produtos, clientes, pedidos e vendedores
- **Cadastro de produtos** com nome, categoria, unidade, preços, quantidade mínima e emoji
- **Importação em massa** via arquivo CSV — ideal para grandes catálogos
- **Gerenciamento de vendedores** com número de WhatsApp individual por vendedor
- **Lista de clientes** cadastrados automaticamente a cada pedido realizado

### 📋 Histórico de Pedidos

- Registro completo de todos os pedidos com data, cliente, vendedor e valor
- Identificação automática de tipo de cliente: atacado ou varejo
- Status de envio por pedido

---

## 🚀 Tecnologias

| Tecnologia                                                | Finalidade                               |
| --------------------------------------------------------- | ---------------------------------------- |
| [React 18](https://react.dev/)                            | Biblioteca para construção da interface  |
| [Vite 5](https://vitejs.dev/)                             | Build tool e servidor de desenvolvimento |
| [CSS Modules](https://github.com/css-modules/css-modules) | Estilização isolada por componente       |
| Context API + useReducer                                  | Gerenciamento de estado global           |
| localStorage                                              | Persistência de dados no navegador       |
| [WhatsApp API (wa.me)](https://wa.me/)                    | Envio de pedidos formatados              |

---

## 📁 Estrutura do projeto

```
src/
├── App.jsx                   # Componente raiz
├── utils.js                  # Funções auxiliares
├── styles/
│   └── global.css            # Estilos globais e variáveis de cor
├── context/
│   └── StoreContext.jsx      # Estado global (produtos, carrinho, pedidos...)
├── hooks/
│   └── useCart.js            # Lógica do carrinho
├── components/
│   ├── Navbar.jsx            # Barra de navegação
│   ├── ProductCard.jsx       # Card de produto
│   ├── CartDrawer.jsx        # Painel lateral do carrinho
│   └── OrderModal.jsx        # Modal de finalização de pedido
└── pages/
    ├── Loja.jsx              # Página principal da loja
    ├── Historico.jsx         # Histórico de pedidos
    └── Admin.jsx             # Painel administrativo
```

---

## ⚡ Como rodar localmente

**Pré-requisitos:** [Node.js](https://nodejs.org/) instalado (versão LTS recomendada)

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/zaya-ecommerce.git

# 2. Entre na pasta
cd zaya-ecommerce

# 3. Instale as dependências
npm install

# 4. Inicie o servidor de desenvolvimento
npm run dev
```

Acesse **http://localhost:5173** no navegador.

---

## 📦 Build para produção

```bash
npm run build
```

Gera a pasta `dist/` com os arquivos otimizados prontos para hospedagem.

---

## 🌐 Deploy

O projeto pode ser hospedado gratuitamente em:

- **[Netlify](https://netlify.com)** — arraste a pasta `dist/` após o build
- **[Vercel](https://vercel.com)** — conecte o repositório GitHub e faça deploy automático

---

## 📄 Importação de produtos via CSV

O painel admin suporta importação em massa. Formato esperado:

```csv
Nome,Categoria,Unidade,PreçoVarejo,PreçoAtacado,QtdMinAtacado,Emoji
Caderno 200 folhas,Escolar,un,8.50,6.00,12,📒
Caneta azul cx 50,Escritório,cx,25.00,18.00,6,🖊️
Bucha de banho,Banho,un,3.50,2.20,24,🧽
```

---

## 👨‍💻 Autor

Desenvolvido por Matheus Felipe Rocha

[![GitHub](https://img.shields.io/badge/GitHub-seu--usuario-181717?style=flat&logo=github)](https://github.com/MatheusFelipeRocha)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-seu--perfil-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/matheus-felipe-042259399?utm_source=share_via&utm_content=profile&utm_medium=member_ios)

---

## 📝 Licença

Este projeto foi desenvolvido para uso comercial da empresa Zaya Distribuição / MultCoisas.
