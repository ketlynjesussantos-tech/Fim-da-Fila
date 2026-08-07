# Gitflow — como a gente trabalha junto no mesmo repositório

Regra de ouro: **ninguém commita direto na `main`.** A `main` tem que estar sempre
rodando — se alguém clonar agora, tem que funcionar.

---

## O ciclo, do começo ao fim

```
main  ──●────────────────────●──────>
         \                  /
          ●──●──●──────────●
          sua branch      PR
```

### 1. Atualize a main

Sempre antes de começar. Sua branch tem que nascer do código mais novo:

```bash
git checkout main
git pull
```

### 2. Crie a branch da sua issue

```bash
git checkout -b feat/rota-lanches
```

O nome tem duas partes:

| Prefixo | Quando usar | Exemplo |
|---|---|---|
| `feat/` | coisa nova | `feat/login`, `feat/rota-pedidos` |
| `fix/` | consertar algo quebrado | `fix/imagem-lanche` |
| `docs/` | só documentação | `docs/readme` |

Sem acento, sem espaço, tudo minúsculo, separado por hífen.

### 3. Trabalhe e commite

Commit pequeno e frequente é melhor que um gigante no fim. A mensagem é em
**português, no imperativo**, dizendo o que o commit faz, e cita a issue:

```bash
git add .
git commit -m "Cria a rota GET /lanches (issue #6)"
```

| Boa | Ruim |
|---|---|
| `Cria a rota GET /lanches (issue #6)` | `alteracoes` |
| `Corrige o caminho da imagem no card (issue #31)` | `agora vai` |
| `Adiciona validacao de preco no POST (issue #8)` | `commit` |

Se o commit precisa de um "e" no meio da frase, provavelmente deviam ser dois commits.

### 4. Mande para o GitHub

```bash
git push -u origin feat/rota-lanches
```

O `-u` só na primeira vez. Depois, `git push` puro basta.

### 5. Abra o Pull Request

No GitHub vai aparecer o botão **Compare & pull request**. No corpo do PR, escreva:

- o que você fez, em duas ou três linhas
- como testar (o comando ou o clique exato)
- `Closes #6` na última linha — isso **fecha a issue sozinha** quando o PR entrar

```
Cria a rota GET /lanches, que devolve o cardapio inteiro em JSON.
Ordenei por nome para a lista sair igual a do index.php.

Para testar: GET http://localhost:3000/lanches no testes.http,
tem que voltar 200 com os 7 lanches.

Closes #6
```

### 6. Espere o review

Alguém lê e comenta. Se pedirem mudança, é só commitar na **mesma branch** e dar push
— o PR atualiza sozinho, não precisa abrir outro.

### 7. Depois do merge

```bash
git checkout main
git pull
git branch -d feat/rota-lanches
```

Branch com o trabalho já mergeado só atrapalha. Pode apagar.

---

## Quando der problema

**"Esqueci e commitei na main"** — ainda dá para salvar, se você não deu push:

```bash
git branch feat/minha-coisa     # guarda seu trabalho numa branch
git reset --hard origin/main    # devolve a main ao normal
git checkout feat/minha-coisa   # volta para o seu trabalho
```

**"Deu conflito"** — significa que duas pessoas mexeram na mesma linha. O git marca
assim no arquivo:

```
<<<<<<< HEAD
o que está na main
=======
o que está na sua branch
>>>>>>> feat/sua-branch
```

Você escolhe qual fica (ou junta as duas), **apaga as três linhas de marcação**
(`<<<<<<<`, `=======`, `>>>>>>>`) e commita. Se ficar em dúvida, chama antes de sair
apagando.

> Um arquivo com essas marcações commitado é código quebrado no repositório — o
> `teste.html` deste projeto está assim hoje. Sempre confira o arquivo depois de
> resolver.

**"Minha branch está velha"** — a main andou desde que você começou:

```bash
git checkout main
git pull
git checkout feat/sua-branch
git merge main
```

---

## Resumo

```bash
git checkout main && git pull          # 1. atualiza
git checkout -b feat/assunto           # 2. cria a branch
# ... trabalha ...
git add . && git commit -m "Faz X (issue #N)"
git push -u origin feat/assunto        # 3. envia
# 4. abre o PR no GitHub com "Closes #N"
```
