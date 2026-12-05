# 🎬 VSDE-Cine
 
Sistema web de cinema em que o cliente consulta filmes e sessões, escolhe assentos, compra ingressos e combos, e a equipe valida pagamentos, atende o suporte e gerencia o catálogo. É um projeto didático feito só com HTML, CSS e JavaScript puro, sem backend e sem dependências: todos os dados ficam no `localStorage` do navegador.
 
## Funcionalidades
 
### Público (sem login)
- Lista de filmes em cartaz, com gênero, duração, nota média e selo **Recomendado** (nota média ≥ 7,5).
- Sessões abertas, com data, horário, sala e assentos livres.
- Combos com preço e disponibilidade de estoque.
 
### Cliente
- Cadastro com máscaras de CPF e telefone e validação de todos os campos.
- Compra em quatro passos: sessão, assentos (mapa com a tela ao fundo), combos e pagamento.
- Formas de pagamento: Pix (código simulado), cartão e dinheiro (pago na bilheteria).
- Conferência (checklist) antes de confirmar, com a opção de cancelar a compra sem cobrança.
- Recibo com código do ingresso e **Meus pedidos**, com cancelamento até o início da sessão.
- Solicitação de suporte e avaliação de filmes (nota de 0 a 10 e comentário, uma avaliação por filme).
 
### Atendente e Suporte
- Responder solicitações de clientes.
- Ver e cancelar pedidos.
- Validar pagamentos pendentes e ingressos no **Balcão**, conforme as permissões de cada funcionário.
 
### Gerente
- CRUD de filmes e sessões. Uma sessão só pode ser criada no futuro, em até 12 meses, em sala de 1 a 9, sem conflito de horário na mesma sala.
- Cadastro de produtos e alteração de preço.
- Definição das permissões dos funcionários (`validar` e `suporte`).
- Visão de todos os pedidos e feedbacks.
 
## Perfis e contas de teste
 
Todas as contas usam a senha `123456`.
 
| Perfil | E-mail | Acesso |
|---|---|---|
| Cliente | `cliente@cine.com` | Compra, suporte e feedback |
| Atendente | `atendente@cine.com` | Balcão e suporte |
| Suporte | `suporte@cine.com` | Suporte |
| Gerente | `gerente@cine.com` | Todas as áreas, gerência incluída |
 
O acesso às rotas é controlado por perfil e por permissão. Quem não tem acesso a uma rota é redirecionado.
 
## Regras de negócio
 
- Ingresso fixo de **R$ 30,00** por assento.
- Sala de **30 assentos** (fileiras A–E, 6 assentos cada), com máximo de **8 por pedido**.
- Máximo de 20 unidades de cada combo por pedido, respeitando o estoque.
- Máximo de 5 solicitações de suporte pendentes por cliente.
- Pagamento em dinheiro só libera o ingresso depois da validação no balcão.
- Ingresso identificado por código de 8 caracteres hexadecimais, validável uma única vez.
- Cancelar um pedido libera os assentos e devolve o estoque dos combos. Não é possível cancelar um ingresso já utilizado.
- Um filme com ingressos vendidos não pode ser removido.
 
## Como executar
 
Não há instalação nem build.
 
```bash
git clone https://github.com/Lexios-sla/Site-de-cinema.git
cd Site-de-cinema
```
 
Abra o `index.html` no navegador. Se preferir um servidor local:
 
```bash
python -m http.server 8000
```
 
Depois acesse `http://localhost:8000`.
 
Para restaurar os dados de exemplo, apague a chave `cinema-db-v1` do `localStorage` (DevTools → Application → Local Storage) e recarregue a página. As sessões de exemplo são geradas a partir da data do dia, então o catálogo inicial acompanha a data em que a página é aberta pela primeira vez.
 
## Estrutura do projeto
 
```
Site-de-cinema/
├── index.html                                       # Páginas (views), formulários e estrutura
├── style.css                                        # Design tokens, layout e modo alto contraste
├── script.js                                        # Classes de domínio, "banco" local, rotas e telas
└── diagrama-de-classes-cinema-draw-io-xml (1).xml   # Diagrama de classes (draw.io)
```
 
## Arquitetura
 
O `script.js` é organizado em oito seções:
 
1. **Constantes e utilitários**: formatação, máscaras, validadores e o helper `el()`.
2. **Classes de domínio**, que espelham o diagrama de classes: `Filme`, `Produto`, `Sessao`, `Usuario` → `Cliente` e `Funcionario` → `Suporte`, `Atendente`, `Gerente`, além de `Login`, `PaginaInicial` e `ConfirmarPagamento`.
3. **Banco no navegador**: a classe `Cinema` carrega, valida e salva os dados no `localStorage`, recomeçando com os dados de exemplo se o conteúdo salvo estiver corrompido.
4. **Estado da aplicação**: usuário logado, carrinho e pagamento em andamento.
5. **Rotas por `#hash`** com controle de acesso por perfil.
6. **Renderizadores**, um por página.
7. **Eventos dos formulários**.
8. **Inicialização**.
 
As regras de permissão e validação ficam nas próprias classes, não só na interface.
 
## Acessibilidade
 
- Link "Pular para o conteúdo" e foco visível por teclado.
- Controles de tamanho do texto (A− / A+) e modo de alto contraste, com a preferência salva.
- Regiões `aria-live` para avisos, resumo e conferência de pagamento.
- Respeito a `prefers-reduced-motion`.
