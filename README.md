# PDV para assistência técnica de celulares

Sistema web que desenvolvi para uma loja de conserto de celulares e que está em uso pela loja. Por isso o código-fonte fica num repositório privado. Este repositório apresenta o projeto: o que o sistema faz, como foi construído e as decisões que tomei, sem expor código, dados ou a identidade do cliente.

![Painel, ordem de serviço no celular e frente de caixa do sistema](docs/vitrine.png)

As telas acima usam dados fictícios.

## O que o sistema faz

- **Clientes:** cadastro, busca, edição e histórico de serviços de cada cliente, com atalho para o WhatsApp.
- **Ordens de serviço:** status (aberto, em andamento, aguardando peça, pronto, entregue, cancelado), busca, filtro e alerta de prazo atrasado. Cada ordem tem uma lista de serviços com valor, e o total é calculado com desconto.
- **Fotos do aparelho:** várias por ordem, pela câmera do celular ou pela galeria. As imagens são reduzidas no navegador antes do envio.
- **Frente de caixa:** venda de produtos e cobrança de ordens de serviço, abertura e fechamento de caixa, entradas e saídas, cancelamento de venda.
- **Painel:** ordens em aberto, prontas para retirada e atrasadas, faturamento do mês, valores a receber e espaço de armazenamento usado.
- **Impressão** da ordem de serviço com termos e espaço para assinatura do cliente.

## Stack

| Parte | Tecnologia |
|---|---|
| Back-end | Cloudflare Workers (JavaScript) |
| Banco de dados | Cloudflare D1 (SQLite), com migrations versionadas |
| Arquivos | Cloudflare R2, para as fotos |
| Front-end | HTML, CSS e JavaScript sem framework, servidos como assets estáticos |
| Deploy | Wrangler CLI |

## Arquitetura

```mermaid
flowchart LR
    U[Navegador / celular da loja] -->|HTTPS| W[Cloudflare Worker<br/>API REST + telas]
    W --> D[(D1 - SQLite<br/>clientes, ordens, caixa, vendas)]
    W --> R[(R2<br/>fotos dos aparelhos)]
```

O banco tem tabelas de clientes, ordens, serviços, fotos, produtos, vendas e itens de venda, caixas e movimentos de caixa, além de sessões e tentativas de login. A estrutura evoluiu em cinco migrations, conforme a loja pediu novas funções (frente de caixa, termos na ordem de serviço, manutenção cobrada no caixa).

## Decisões de projeto

- **Custo zero para a loja.** Toda a infraestrutura cabe no plano gratuito da Cloudflare. Nos Workers e no D1, passar do limite faz a requisição ser recusada, sem gerar cobrança. No R2 o próprio sistema bloqueia novos envios de foto antes de chegar ao limite gratuito, e o uso aparece no painel.
- **Dados sob controle do cliente.** O deploy é feito numa conta da Cloudflare no nome da loja.
- **Acesso protegido.** Login com sessão em cookie HttpOnly e SameSite, senha guardada como secret da Cloudflare (fora do código) e registro de tentativas de login.
- **Consultas ao banco com prepared statements**, sem montar SQL com texto do usuário.
- **Backup.** O D1 guarda histórico para voltar o banco a um ponto dos últimos dias, e o banco inteiro pode ser exportado em SQL.

## Sobre o código

O código é privado porque o sistema está em produção e guarda dados dos clientes da loja. Posso mostrar o código e o sistema rodando com dados fictícios numa entrevista.

Contato: [jvreisb@outlook.com](mailto:jvreisb@outlook.com) · [Perfil no GitHub](https://github.com/Jaumbitin)
