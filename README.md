![Observabilidade própria](preview.jpg)

# Observabilidade própria

**Registro, painel de status e um vigia do banco, feitos em casa.**

Em operação. [Ver a página](https://arturgabriel153.github.io/Observabilidade-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

Servidor próprio não tem o painel bonito da nuvem. Sem vigia, um backup parado, um certificado vencendo ou um erro repetido só aparecem quando alguém reclama.

## A solução

Três peças pequenas. O Registro lê os logs e agrupa erros, o Painel de Status testa cada sistema de ponta a ponta e o Database Guardian audita o PostgreSQL. Tudo termina numa TV na parede.

| 111 | 30 min | 60 s | 3 |
|:---:|:---:|:---:|:---:|
| verificações no banco | entre auditorias | entre sondas | cópias em lugares diferentes |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/01.jpg" alt="Sites testados de ponta a ponta">

*Sites testados de ponta a ponta*

<img src="imagens/02.jpg" alt="Recursos do servidor e internet">

*Recursos do servidor e internet*

<img src="imagens/03.jpg" alt="Erros agrupados, com o que já parou em segundo plano">

*Erros agrupados, com o que já parou em segundo plano*

<img src="imagens/04.jpg" alt="Quem usou e quedas">

*Quem usou e quedas*

<img src="imagens/05.jpg" alt="Energia e alertas">

*Energia e alertas*

## O que ele faz

- **Sonda de ponta a ponta.** Testa pela internet, pela rede interna, o site e a API de cada sistema.
- **Erros agrupados.** A mesma falha repetida vira uma linha com contagem, não mil linhas.
- **Quem usou.** Pessoas e ações das últimas 24 horas.
- **Vigia do banco.** Permissões, conexões, backups e regras de negócio conferidos a cada 30 minutos.
- **Backups à vista.** Três cópias em lugares diferentes, com a idade de cada uma.
- **Energia.** Quedas de luz e dias sem interrupção.

## O caminho

```mermaid
flowchart LR
    e0["Sondas e logs"] --> e1
    e1["Agrupamento"] --> e2
    e2["Regra de gravidade"] --> e3
    e3["Pendência na TV"] --> e4
    e4["Marcado como visto"]
```

## Decisões de projeto

### Somente leitura por construção

O Guardian roda dentro de transação que o próprio banco impede de escrever. Um vigia não pode causar o problema que procura.

### Erro parado não chama atenção

O que não se repete há duas horas continua na lista, mas sai do destaque. Painel que grita sempre deixa de ser lido.

### Intervalo que encurta

Normalmente a sonda roda a cada 60 segundos. Havendo falha, passa a conferir a cada 5, e a duração da queda fica precisa.

## Tecnologias

Node.js, Express, PostgreSQL, SQL, Bash, cron, Docker, Proxmox.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
