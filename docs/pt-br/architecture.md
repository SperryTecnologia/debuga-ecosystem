[English](../en/architecture.md) · [Voltar ao README](../../README.pt-BR.md)

# Arquitetura pública

Esta página mostra relações funcionais em alto nível. Ela traz o que os sites oficiais já publicam e declarações da Sperry Tecnologia: o resultado do piloto, o estado do atendimento com IA e o estágio do Agente Debuga.

## O ecossistema

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 38, "padding": 9}}}%%
flowchart TB
    ST["Sperry Tecnologia"] --> DB["Debuga"]
    DB --> VOZ["Debuga Voz<br/>atende e encaminha ligações"]
    DB --> REDE["Debuga Rede<br/>diagnostica falhas"]
    DB --> AG["Agente Debuga<br/>planeja, executa, verifica"]
    VOZ --> T["Ramais da equipe"]
    REDE --> O["Um operador aprova"]
    AG --> R["O responsável pelo sistema decide"]
    classDef product fill:#0a0d09,stroke:#4a5835,stroke-width:1.5px,color:#eef0e6
    classDef edge fill:transparent,stroke:#7d8674,stroke-width:1px
    class VOZ,REDE,AG product
    class ST,DB,T,O,R edge
```

A terceira linha mostra os produtos. Todo caminho termina em pessoas no comando. Isto é o desenho, não o estado: veja [Produtos](products.md).

## O caminho de uma ligação no Debuga Voz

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

## Princípios publicados

- **Asterisk mínimo.** O Debuga Voz é baseado em Asterisk, e o Asterisk só carrega os módulos que o Debuga usa.
- **Isolamento entre empresas.** Cada empresa fica isolada das outras. Isso está em laboratório.
- **IA opcional.** A central funciona com ou sem IA, e a escolha vale para a central inteira.
- **Local primeiro.** O Debuga Voz Local, foco atual, é pensado para rodar dentro da rede do próprio cliente. Sem Internet, o desenho mantém ramais, chamadas internas e contingência, a homologar; a IA e os troncos da operadora dependem de Internet.
- **Uma pessoa decide.** No Debuga Rede, a IA apoia e uma pessoa aprova. No Agente Debuga, a autonomia é supervisionada e quem responde pelo sistema decide.

## O que deliberadamente não é publicado

- Código-fonte dos produtos e configuração interna de IA.
- Detalhes de infraestrutura: endereços, hosts, portas, topologia.
- Procedimentos operacionais e evidências do laboratório ou do piloto.
- Dados de clientes e a identidade do piloto.

Fora os dois diagramas acima, esta página não traz diagramas de componentes, protocolos, interfaces nem fluxos de dados. Isso é deliberado.
