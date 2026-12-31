# Registro e fechamento de acionamentos

**Todo pedido vira um acionamento numerado na hora em que chega, e nenhum some até o fechamento do mês.** Feito para uma empresa de pronta resposta, que perdia cobrança porque os pedidos ficavam espalhados em grupos de WhatsApp e, no fim do mês, ninguém achava mais o que tinha sido feito.

Feito para usar no computador e no celular: a central trabalha no computador ou no celular, e a equipe de pronta resposta em campo manda notas e fotos pelo celular.

> Este repositório é só a **apresentação** do projeto. O código e as telas são privados.

| | |
|---|---|
| **23** telas | 22 da central e 1 página para a equipe de pronta resposta em campo, no celular e no computador |
| **24** migrações de banco | PostgreSQL, com 23 tabelas fechadas e acesso só por funções |
| **102** funções públicas no banco | cada uma confere o perfil de quem chama |
| **683** testes automáticos | 588 de banco, regras e servidor e 95 de tela no navegador, todos passando |
| **3** perfis | operacional, supervisor e administrativo, com a trava no servidor |
| **90** envios de código | por 30 pedidos de junção revisados |

**Tecnologias:** React 19, TypeScript, Vite, Supabase (PostgreSQL e login), Cloudflare Workers, jsPDF, Vitest e Playwright. Análise de segurança com Semgrep em todo envio.

## Mapa do processo

```mermaid
flowchart LR
    P["Pedido do cliente"] --> A["Abertura<br/>número na hora"]
    A --> AG["Agentes do cadastro<br/>saída, chegada, fim e km"]
    AG --> CK["Checklist por agente<br/>4 fotos"]
    L["Link do agente<br/>notas e fotos, sem login"] --> NC["Notas de custo"]
    NC --> CK
    CK --> F["Finalizar"]
    A -.->|cliente cancelou| C["Cancelado<br/>decisão de cobrança"]
    F --> M["Lista do mês"]
    C --> M
    M --> FC["Fechamento por cliente<br/>PDF e Excel"]
    FC --> D["DRE e painel"]
```

## As partes do sistema

Cada perfil vê só o que é dele. A trava está no banco, não na tela.

```mermaid
flowchart LR
    U1["Operacional"] --> P1["Abre, edita, anexa<br/>não vê preço nem cobrança"]
    U2["Supervisor"] --> P2["Libera foto que falta, com motivo<br/>reabre caso<br/>não vê cobrança"]
    U3["Administrativo"] --> P3["Preços, fechamento do mês<br/>DRE, usuários"]
    U4["Equipe de pronta resposta em campo"] --> P4["Link de 3 dias<br/>só daquele acionamento"]
    P1 & P2 & P3 --> F["Funções do banco<br/>conferem o perfil"]
    P4 --> W["Servidor confere o link"] --> F
    F --> T[("Tabelas fechadas<br/>ninguém lê direto")]
```

## O que ele faz

| Área | O que resolve |
|---|---|
| Abertura | Número único e sequencial já na abertura. Se a sequência falhar um dia, a tela mostra. |
| Preços por cliente | Valor fixo, franquias de hora e km, excedentes e segundo agente de carona, com data de início. O preço que vale é o do dia do pedido. |
| Prestadores | Todo agente vem do cadastro, com a própria negociação. O que pagar a cada um sai calculado. |
| Checklist | Por agente: km inicial, km final, agente junto à placa e localização. Foto que falta só sai com motivo de supervisor ou administrativo. |
| Link do agente | O agente manda notas e fotos pelo celular, sem login. O link vence em 3 dias e só vê aquele caso. |
| Notas de custo | Pedágio, alimentação e outros pertencem ao acionamento e saem na linha de quem pagou. Nota sem conferir impede finalizar. |
| Cancelamento | Status próprio. O administrativo decide se cobra e quanto, com motivo; sem decisão, o mês daquele cliente não fecha. |
| Fechamento | Por cliente: o pendente de um não trava os outros. Guarda uma cópia das linhas, dos preços e do total. Sai em PDF e Excel. |
| DRE e painel | Receita dos fechamentos, custos com prestadores e despesas fixas lançadas depois do contador. Valores só para o administrativo. |
| Fotos | Guardadas por 1 ano, com aviso 30 dias antes. Caso em disputa não perde foto. |

## O que roda sem ninguém abrir o sistema

| Quando | O que acontece | O que sobra para a pessoa |
|---|---|---|
| A cada minuto | Copia cada abertura para um diário fora do banco. | Nada; se o banco voltar de um backup, o diário mostra o que relançar |
| A cada 30 segundos, com a ficha aberta | Atualiza a ficha do acionamento com o que chegou pelo link. | Conferir as notas novas |

## Como os dados se ligam

Tudo gira em torno do acionamento. O que pertence a ele nunca é apagado.

```mermaid
flowchart LR
    CL["Cliente"] --> PR["Preço com data"] --> AC(("Acionamento"))
    CL --> AC
    PS["Prestador"] --> AG["Agente no caso"] --> AC
    AC --> FO["Fotos e checklist"]
    AC --> NO["Notas de custo"]
    AC --> HI["Histórico"]
    AC --> FE["Fechamento do mês<br/>cópia congelada"] --> DRE["DRE"]
```

## Um fluxo passo a passo: o fechamento do mês

```mermaid
flowchart LR
    S["Mês acabou"] --> Q{"Tem pendente<br/>deste cliente?"}
    Q -->|sim| P["Mostra o que falta e para"]
    Q -->|não| T["Trava os casos do mês"] --> C["Calcula no banco<br/>em decimal exato"]
    C --> G["Guarda a cópia<br/>linhas, preços e total"] --> R["PDF e Excel<br/>da mesma fonte"]
    G -.->|caso esquecido| RA["Administrativo reabre<br/>com motivo"]
```

- **Pendente não passa para o mês seguinte.** Ou o caso entra no fechamento, ou o mês daquele cliente não fecha.
- **Preço mudado depois não mexe no mês fechado.** O fechamento mostra a cópia, não refaz a conta.
- **Faltou hora ou km, o valor fica "a calcular".** Nunca vira zero.
- **Para o cliente, nunca o nome do agente.** PDF e Excel identificam o caso pelo número e pela placa, e o agente só como "Agente 1" ou "Agente 2".

## Estrutura

```mermaid
flowchart LR
    U1["Central<br/>(computador e celular)"] --> WEB
    U2["Agente<br/>(celular, pelo link)"] --> WEB
    WEB["Telas<br/>React + TypeScript"] --> W
    subgraph W["Servidor: Cloudflare Workers"]
        direction TB
        API["Fotos, notas, link e usuários"]
        CR["Rotinas agendadas"]
    end
    WEB -->|login| DB
    W --> DB[("Supabase<br/>PostgreSQL, funções<br/>que conferem o perfil")]
    W --> ST["Armazenamento fechado<br/>fotos e notas"]
    W --> DI["Diário fora do banco"]
```

## Problemas reais e como resolvi

### A numeração do banco pula número quando uma abertura falha
**Decisão:** O número sai de um contador na mesma transação da abertura, e não da sequência automática do PostgreSQL. Cada pedido leva uma chave, e o mesmo pedido enviado duas vezes abre um caso só.

**Resultado:** 50 aberturas ao mesmo tempo dão 50 números seguidos, sem salto nem repetição. Com a sequência automática, o mesmo teste falha.

### O operacional não pode ver preço nem valor cobrado
**Decisão:** As tabelas ficam fechadas para todos. As telas só chamam funções do banco, e cada função confere o perfil de quem chama.

**Resultado:** Um teste chama todas as funções públicas como operacional e como supervisor, inclusive os caminhos de erro, com um preço marcado que nunca pode aparecer. Função nova que fica fora da lista derruba o teste.

### Ninguém pode apagar um acionamento, nem direto no banco
**Decisão:** Gatilhos no banco recusam apagar as tabelas principais, e o histórico não aceita nem alteração. Cancelar é um status, não uma exclusão.

**Resultado:** O que foi aberto continua lá, para qualquer caminho de acesso, e aparece no fechamento.

### Cliente sem preço gerava caso que nunca podia ser cobrado
**Decisão:** A trava ficou no banco: sem preço válido no dia do pedido, não se abre acionamento, nem por edição que troque o cliente ou a hora.

**Resultado:** O caso não fica preso sem fechamento. A tela mostra o cliente como "sem preço" e manda pedir o preço ao administrativo.

### A equipe de pronta resposta em campo não tem login
**Decisão:** Um link por agente, que vence em 3 dias e só recebe notas e fotos daquele caso. O código vai depois do "#", que o navegador não manda ao servidor, e o banco guarda só uma versão embaralhada dele.

**Resultado:** O código não fica em registro de acesso, e quem achar um link antigo não vê nada de outro caso.

### A foto da câmera passava do tempo de processamento do plano grátis
**Decisão:** Medi o tempo de cada etapa e passei a reduzir a imagem no próprio aparelho antes de enviar.

**Resultado:** A foto chega dentro do limite, e o servidor só confere o formato e guarda.

## Qualidade e segurança

- **Regra escrita antes do código.** Cada regra tem data e origem. O que foi só proposto fica marcado como provisório até ser confirmado.
- **Teste que precisa falhar.** Para provar que os testes pegam erro, travas foram quebradas de propósito (numeração, exclusão liberada, envio repetido), e os testes falharam em todas.
- **Revisão com contexto limpo.** As mudanças grandes passaram por uma segunda revisão que só via a mudança; cada falha achada foi corrigida com um teste que a cobre.
- **Verificação em todo envio.** Lint, tipos, testes de banco e de tela, auditoria das dependências, busca por chave secreta no código e análise de segurança com regras próprias, provadas contra uma isca antes de cada análise.
- **Celular e computador.** As telas são testadas de 360 a 1920 px de largura, e girar o aparelho não apaga o que foi digitado.
- **Dinheiro em decimal exato.** As contas rodam no banco, em decimal, arredondadas ao centavo.

## Estado atual

- **Pronto e em ambiente de teste, só com dados fictícios.** As quatro partes do plano estão no código: abertura, preços e prestadores com fotos e link, fechamento, e relatórios.
- **Ainda não está em operação.** Antes de um piloto faltam as contas de produção, a segunda cópia das fotos, a cópia diária do banco fora do provedor e o segundo fator de login para supervisor e administrativo.
- **O ambiente de teste não tem o diário fora do banco**, porque o armazenamento dele pede dados de pagamento. O diário foi testado só nesta máquina.

<details>
<summary>Como os números foram contados</summary>

- **23 telas:** endereços do roteador das telas, mais a tela de entrada e a página do link do agente.
- **24 migrações e 23 tabelas:** arquivos de migração e tabelas criadas no esquema fechado.
- **102 funções:** funções criadas no esquema público do banco.
- **683 testes:** da última verificação do ramo principal (588 Vitest e 95 Playwright).
- **90 envios e 30 junções:** commits e pedidos de junção no ramo principal.

</details>

## Sobre o código

O código é privado, porque contém regras de um cliente real. Por isso também não há fotos de telas aqui. Mostro o sistema e explico as decisões em conversa.
