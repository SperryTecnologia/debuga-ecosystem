<h1 align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/debuga-hero-compact.svg" />
    <img src="assets/debuga-hero.svg" alt="Debuga: Debuga Voz, Debuga Rede e Agente Debuga, da Sperry Tecnologia" width="100%" />
  </picture>
</h1>

<p align="center">
  <a href="#produtos"><b>Produtos</b></a> ·
  <a href="#arquitetura"><b>Arquitetura</b></a> ·
  <a href="#adoção-do-debuga-voz"><b>Adoção</b></a> ·
  <a href="docs/pt-br/roadmap.md"><b>Roadmap</b></a> ·
  <a href="#perguntas-frequentes"><b>Perguntas</b></a> ·
  <a href="SECURITY.pt-BR.md"><b>Segurança</b></a>
  <br />
  <a href="README.md">English</a> · Português (Brasil)
</p>

<h3 align="center">IA para atender clientes, cuidar da infraestrutura e transformar objetivos em ações.</h3>

<p align="center">
  Debuga é a marca de IA aplicada da <a href="https://www.sperrytecnologia.com.br">Sperry Tecnologia</a>. Este repositório é a documentação pública: o que é cada produto, o que já funciona, o que está sendo construído e o que ainda não existe.
</p>

> [!IMPORTANT]
> **Só documentação.** O código-fonte dos produtos é privado, e nenhum produto Debuga está aberto para contratação.

## Produtos

### <img src="assets/brand/dot-voz.svg" width="11" height="11" alt="" /> Debuga Voz

Central telefônica empresarial baseada em Asterisk. O atendimento com IA é opcional: a central funciona com ou sem ele. Veja [voz.debuga.ai](https://voz.debuga.ai).

<img src="assets/status/proven-pt.svg" height="22" align="absmiddle" alt="Comprovado em piloto:" /> Ramais, chamadas internas e áudio nos dois sentidos, em piloto real.<br />
<img src="assets/status/lab-pt.svg" height="22" align="absmiddle" alt="Em laboratório:" /> Grupos de toque, horários e feriados, contingência quando ninguém atende.<br />
<img src="assets/status/proven-pt.svg" height="22" align="absmiddle" alt="Comprovado em piloto:" /> Atendimento com IA, no nosso piloto interno: a atendente por voz atende em português, identifica quem liga (empresa, escritório ou pessoa) e direciona a ligação para o ramal certo. Ainda não está à venda.<br />
<img src="assets/status/validation-pt.svg" height="22" align="absmiddle" alt="Em validação:" /> Ligações recebidas da operadora.

Cada recurso e o seu estágio estão em [Debuga Voz: recursos e estágios](docs/pt-br/debuga-voz.md). Download, guias de instalação e progresso das versões: **[debuga-voz-releases](https://github.com/SperryTecnologia/debuga-voz-releases/blob/main/README.pt-BR.md)**, em breve.

### <img src="assets/brand/dot-rede.svg" width="11" height="11" alt="" /> Debuga Rede

IA para diagnosticar falhas e apoiar a operação da infraestrutura, com a IA apoiando e uma pessoa aprovando. Veja [debuga.ai/rede](https://debuga.ai/rede).

<img src="assets/status/development-pt.svg" height="22" align="absmiddle" alt="Em desenvolvimento:" /> Fase inicial. Ainda não pode ser usado. Seis áreas estão planejadas e nenhuma está concluída.

### <img src="assets/brand/dot-agente.svg" width="11" height="11" alt="" /> Agente Debuga

IA agêntica para planejar, executar e verificar tarefas de engenharia e segurança, com autonomia supervisionada. Veja [debuga.ai/agente](https://debuga.ai/agente).

<img src="assets/status/development-pt.svg" height="22" align="absmiddle" alt="Em desenvolvimento:" /> Fundação técnica. Nenhuma funcionalidade concluída.

**Comprovado em piloto** quer dizer que funcionou em uso real controlado. Não é oferta comercial. Todos os rótulos estão definidos em [Rótulos de estado](docs/pt-br/status-labels.md).

## Arquitetura

Como uma ligação percorre o produto completo, com o estágio real de cada parte hoje.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 26, "rankSpacing": 42, "padding": 10, "curve": "basis"}}}%%
flowchart TB
    IN["Ligação recebida<br/>tronco SIP da operadora"] -.-> PBX["Debuga Voz<br/>baseado em Asterisk"]
    PBX --> HR{"Expediente<br/>e feriados"}
    HR -->|"aberto · IA ligada"| AI["Atendente por voz<br/>identifica a empresa,<br/>o escritório ou a pessoa"]
    HR -->|"aberto · IA desligada"| EXT["Ramal ou<br/>grupo de toque"]
    HR -->|"fechado"| OFF["Fora do expediente<br/>ramal de plantão<br/>ou mensagem"]
    AI ==>|"direciona a ligação"| EXT
    AI -.->|"direciona a ligação"| MOB["Celular e<br/>outros canais"]
    classDef proven fill:#0a0d09,stroke:#c7e46f,stroke-width:2px,color:#eef0e6
    classDef lab fill:#0a0d09,stroke:#9caf7a,stroke-width:1.5px,color:#eef0e6
    classDef validation fill:#0a0d09,stroke:#9caf7a,stroke-width:1.5px,stroke-dasharray:6 4,color:#eef0e6
    classDef planned fill:transparent,stroke:#7d8674,stroke-width:1.2px,stroke-dasharray:2 4,color:#a7b09d
    class PBX,AI,EXT proven
    class HR,OFF lab
    class IN validation
    class MOB planned
    linkStyle 0 stroke:#9caf7a,stroke-width:1.5px
    linkStyle 1,2,3,4 stroke:#9caf7a,stroke-width:1.6px
    linkStyle 5 stroke:#c7e46f,stroke-width:3px
    linkStyle 6 stroke:#7d8674,stroke-width:1.2px
```

Como ler: **verde-claro**, com linha e borda grossas, está comprovado no nosso piloto interno (a atendente atende, identifica quem liga e direciona para um ramal, além das chamadas entre ramais). **Verde contínuo** está em laboratório (expediente, feriados, grupos de toque, fora do expediente). **Tracejado** está em validação (ligações de uma operadora real). **Cinza pontilhado** está planejado (celular e outros canais). Ligações para fora continuam bloqueadas por padrão.

O que o site do produto publica sobre o desenho:

- A central é baseada em Asterisk, e o Asterisk só carrega os módulos que o Debuga usa.
- Cada empresa fica isolada das outras. Isso está em laboratório.
- A IA é opcional. A empresa escolhe se a IA atende primeiro ou se a ligação vai direto aos ramais.
- O Debuga Voz Local, foco atual, é pensado para rodar dentro da rede do próprio cliente, depois de uma avaliação técnica. Nada está liberado para venda.

Nada além desse nível é publicado. Veja [Arquitetura pública](docs/pt-br/architecture.md).

## Adoção do Debuga Voz

Seis etapas, da avaliação técnica à virada controlada, com a nova central montada ao lado da atual antes da troca. O site do produto rotula esse caminho como em validação: é um processo, não uma promessa de resultado. Nada é contratado nem ativado automaticamente. Veja [Adoção do Debuga Voz](docs/pt-br/adoption.md).

## Segurança

O que o site do produto diz sobre o desenho do Debuga Voz. Não são garantias: cada item traz o seu estágio.

- As ligações de saída são bloqueadas por padrão.
- As ligações não são gravadas nem transcritas. As duas coisas estão planejadas.
- Cada empresa fica isolada das outras. Isso está em laboratório.
- A chave de IA do próprio cliente fica só no servidor, cifrada. Isso está em validação.

Para relatar uma vulnerabilidade, siga o [SECURITY.pt-BR.md](SECURITY.pt-BR.md). Este repositório nunca publica código-fonte, configuração interna de IA, detalhes de infraestrutura, procedimentos operacionais nem dados de clientes.

## Documentação

| Documento | English | Português |
|---|---|---|
| Debuga Voz: recursos e estágios | [debuga-voz.md](docs/en/debuga-voz.md) | [debuga-voz.md](docs/pt-br/debuga-voz.md) |
| Os três produtos | [products.md](docs/en/products.md) | [products.md](docs/pt-br/products.md) |
| Arquitetura pública | [architecture.md](docs/en/architecture.md) | [architecture.md](docs/pt-br/architecture.md) |
| Adoção e responsabilidades | [adoption.md](docs/en/adoption.md) | [adoption.md](docs/pt-br/adoption.md) |
| Roadmap, sem datas | [roadmap.md](docs/en/roadmap.md) | [roadmap.md](docs/pt-br/roadmap.md) |
| Perguntas frequentes | [faq.md](docs/en/faq.md) | [faq.md](docs/pt-br/faq.md) |
| Rótulos de estado | [status-labels.md](docs/en/status-labels.md) | [status-labels.md](docs/pt-br/status-labels.md) |
| Repositórios legados | [legacy.md](docs/en/legacy.md) | [legacy.md](docs/pt-br/legacy.md) |

**Para clientes:** comece por uma [avaliação técnica](https://voz.debuga.ai/#formulario) ou experimente o [simulador](https://voz.debuga.ai/#simulador) no navegador.

**Para integradores:** instalação, atualização, retorno de versão e conferência dos pacotes estão em [debuga-voz-releases](https://github.com/SperryTecnologia/debuga-voz-releases/blob/main/README.pt-BR.md), como rascunho até a primeira versão. Não há referência pública de API nem SDK. Aparelhos SIP são avaliados por modelo e firmware, e não existe lista pública de modelos homologados.

## Perguntas frequentes

<details>
<summary><b>Posso contratar ou assinar um produto Debuga hoje?</b></summary>

Não. Nenhum dos três produtos está aberto para contratação. Você pode pedir uma avaliação técnica do Debuga Voz ou registrar o seu interesse em [debuga.ai](https://debuga.ai).
</details>

<details>
<summary><b>O Debuga Voz funciona sem IA?</b></summary>

Sim. Segundo o site do produto, esse modo foi provado em laboratório sem chamar nenhum provedor externo.
</details>

Mais respostas nas [Perguntas frequentes](docs/pt-br/faq.md).

## Repositórios legados

Seis repositórios anteriores desta conta pertencem à geração anterior do Debuga. Continuam públicos para consulta, não estão em desenvolvimento e não descrevem os produtos acima. A lista está em [Repositórios legados](docs/pt-br/legacy.md).

## Licença

Este conteúdo é documentação pública da Sperry Tecnologia. Todos os direitos reservados. O código-fonte dos produtos é privado e não é licenciado por meio deste repositório.

## Contato

- **Debuga:** [debuga.ai](https://debuga.ai), com formulário para registrar interesse
- **Debuga Voz:** [voz.debuga.ai](https://voz.debuga.ai), com pedido de [avaliação técnica](https://voz.debuga.ai/#formulario)
- **Sperry Tecnologia:** [sperrytecnologia.com.br](https://www.sperrytecnologia.com.br) · [formulário de contato](https://www.sperrytecnologia.com.br/diagnostico)
- **Relato de vulnerabilidades:** em privado, pelo GitHub, como descrito em [SECURITY.pt-BR.md](SECURITY.pt-BR.md)

<p align="center">
  <sub>Debuga é uma marca da <a href="https://github.com/SperryTecnologia">Sperry Tecnologia</a> · Porto Alegre, Brasil</sub>
</p>
