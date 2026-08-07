# Fim da Fila

Sistema de venda antecipada de lanches da cantina. O aluno compra na véspera, paga por
PIX e recebe um **código de retirada de 3 caracteres**. No dia seguinte é só mostrar o
código no balcão — e não pegar fila.

> **Proposta:** migrar o back-end de **PHP → Node.js + Express + SQLite**, mantendo o
> front-end como está (HTML, CSS e JS puro). O sistema PHP continua funcionando
> enquanto a gente migra peça por peça, sem quebrar nada. Ninguém fica sem sistema no
> meio do caminho.
>
> **Nada do que vocês fizeram vai ser apagado.** A pasta `php/` fica no repositório o
> tempo todo, e é contra ela que a gente confere se o Node ficou certo.

---

## Por que fazer isso

Abre o `php/comprar.php` e conta quantas coisas diferentes aquele arquivo faz: confere
os dados, busca o cliente, busca o lanche, confere o estoque, calcula o preço, calcula
a data de retirada, sorteia o código, grava no banco **e ainda imprime o HTML da
tela**. Nove coisas, um arquivo só.

Agora imagina que você quer mudar só a cor de um botão dessa tela. Você tem que abrir
o arquivo que tem a regra de preço dentro. É por isso que dá medo de mexer.

Separar em `backend/` (a regra) e `frontend/` (a tela) resolve isso: dá para trocar a
tela inteira sem encostar na regra, e testar a regra sem abrir o navegador.

E tem uma segunda razão. Tem coisa no sistema que **hoje não funciona**, e a migração é
a chance de fechar:

- Editar um lanche no painel não funciona, o formulário grava o nome no lugar do
  preço e da quantidade.
- Não existe botão para marcar um pedido como entregue.
- Qualquer pessoa consegue aprovar o próprio pedido, porque as páginas de aprovação não
  conferem quem está mandando o pedido.
- As imagens dos lanches não aparecem (o caminho fica duplicado).
- O preço não aceita centavos, o banco arredonda R$ 6,50 para R$ 6.

---

## Progresso

`░░░░░░░░░░░░░░░░░░` **0%** — 0/34 issues concluídas

| Fase | Foco | Progresso |
|---|---|---|
| 0 | Preparar (pastas + banco) | 0% (0/4) |
| 1 | API de lanches | 0% (0/6) |
| 2 | Login e senha protegida | 0% (0/5) |
| 3 | Pedidos e as regras do sistema | 0% (0/6) |
| 4 | Telas conversando com a API | 0% (0/8) |
| 5 | Fechar o que estava quebrado | 0% (0/4) |
| 6 | Aposentar o PHP | 0% (0/1) |

> O progresso fica nos **Milestones** do GitHub — a barra sobe sozinha quando
> a issue fecha. A tabela acima é um retrato, atualizado de vez em quando.

---

## As fases

| Fase | O que entra | O que você aprende |
|---|---|---|
| **0** | Criar `backend/` e `frontend/`, mover os arquivos, traduzir o banco do MySQL para SQLite | Organização de projeto, SQL de criação de tabela |
| **1** | As rotas do cardápio: listar, buscar, criar, editar, apagar lanche | CRUD completo numa API — dá para fazer com o que já vimos em aula |
| **2** | Cadastro com senha protegida, login, logout, e travar as rotas de administrador | Hash de senha, sessão, middleware, 401 e 403 |
| **3** | Comprar lanche, ver os pedidos, aprovar, entregar, cancelar | As regras do sistema no lugar certo, e por que login vem antes disso |
| **4** | Cada tela buscando os dados na API | `fetch`, montar HTML com dados, e por que escapar texto |
| **5** | Consertar o que nunca funcionou | Testar o caso que dá errado, não só o que dá certo |
| **6** | Desligar o PHP | Fechar uma migração |

A ordem importa: a Fase 3 depende do login da Fase 2 (sem saber quem está comprando,
não dá para gravar o pedido no nome de ninguém), e a Fase 4 depende das rotas
existirem.

---

## Estrutura proposta

```
Fim-da-Fila/
├── backend/          o servidor Node: rotas, regras e banco
│   ├── server.js
│   ├── db.js  schema.sql
│   ├── routes/       uma por recurso: lanches, pedidos, sessao, clientes
│   └── middlewares/  quem pode entrar em cada rota
├── frontend/         as telas: HTML, CSS e JS
│   ├── *.html
│   ├── css/          os mesmos arquivos de sempre, sem reescrever nada
│   └── js/
├── php/              o sistema atual FICA, como referência da migração
├── docs/
└── README.md
```

O `css/` não é reescrito. As telas mantêm os mesmos nomes de classe. O que muda é
**onde cada coisa mora**, não como ela é.

---

## Como contribuir

1. Escolha uma **issue aberta** e se atribua a ela, para ninguém pegar a mesma.
2. Leia o `Origem:` na issue, ele diz qual arquivo `.php` faz aquilo hoje. Abre esse
   arquivo e entende o que ele faz antes de escrever qualquer linha.
3. Crie sua branch a partir da `main` (veja o [GITFLOW.md](docs/GITFLOW.md)).
4. Implemente e **teste comparando com o PHP**, o comportamento tem que ser o mesmo
   (ou melhor, quando a issue disser que era um defeito).
5. Abra o PR fechando a issue. Cada uma que fecha empurra a barra de progresso.

---

## Como rodar

**O sistema atual (PHP)** continua igual, nada muda:

```
XAMPP → Apache + MySQL
importar banco_fila (4).sql no phpMyAdmin
abrir http://localhost/Fim-da-Fila/php/home.html
```

**O novo (Node)**, a partir da Fase 1:

```bash
cd backend
npm install
npm run seed     # cria o cardápio e as contas de teste
npm start        # http://localhost:3000
```

**Requisitos:** Node 20 ou mais novo, e o XAMPP que vocês já usam.

---
