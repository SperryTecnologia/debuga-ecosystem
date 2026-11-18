[English](../en/adoption.md) · [Voltar ao README](../../README.pt-BR.md)

# Adoção do Debuga Voz

O site do produto descreve o caminho abaixo e o rotula como em validação. É um processo, não uma promessa de resultado. Nada é contratado nem ativado automaticamente, e preço, prazo e condições só saem em proposta.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 38, "padding": 9}}}%%
flowchart TB
    A["1. Avaliação técnica"] -.-> B["2. Levantamento<br/>da central atual"]
    B -.-> C["3. Diagnóstico"]
    C -.-> D["4. Implantação em paralelo"]
    D -.-> E["5. Ligações de teste"]
    E -.-> F["6. Virada controlada"]
    classDef edge fill:transparent,stroke:#7d8674,stroke-width:1px
    class A,B,C,D,E,F edge
```

Linhas pontilhadas: o caminho inteiro está em validação.

1. **Avaliação técnica.** Você descreve a central atual no [formulário](https://voz.debuga.ai/#formulario). A equipe da Sperry responde pelo canal que você escolher.
2. **Levantamento.** Ramais, números, aparelhos e operadora.
3. **Diagnóstico.** A compatibilidade é conferida caso a caso.
4. **Implantação em paralelo.** Quando a avaliação indicar, a nova central é montada ao lado da atual.
5. **Testes.** Ligações de teste antes da troca.
6. **Virada controlada.** A troca acontece em horário combinado, com caminho de volta planejado.

## O que a avaliação confere

- Aparelhos e firmware.
- Codecs de áudio.
- Rede local e acesso à Internet.
- Operadora e números atuais.
- Inventário de ramais e números.

A compatibilidade é registrada por modelo e versão testados, nunca por marca. Não existe lista pública de modelos homologados.

## Quem cuida de quê no Debuga Voz Local

Como o site do produto publica:

| Item | O cliente | A Sperry Tecnologia |
|---|---|---|
| Servidor | Fornece e mantém a máquina virtual ou o servidor | Indica os requisitos na avaliação. O dimensionamento ainda está em definição |
| Atualizações | Aplica na própria infraestrutura | Entrega as versões e orienta a aplicação |
| Backup | Executa e guarda os backups do servidor | Orienta o que precisa ser copiado |
| Disponibilidade | Mantém o servidor e a rede local no ar | Suporte. Não há compromisso de disponibilidade definido |
| Conectividade | Internet e rede local | Indica o que a IA exige da conexão |
| Telefonia | Contrata e mantém números e troncos | Configura a central para recebê-los, depois de homologada a operadora |
| Custos | Servidor, rede e operadora | Sob proposta, depois da avaliação técnica |

## O que o Debuga Voz Local não promete

- Funcionar sem Internet: a IA e os troncos dependem da conexão. Pelo desenho, a homologar, ramais, chamadas internas e contingência seguem funcionando.
- Que o seu PABX ou os seus telefones atuais sirvam: isso sai da avaliação.
- Preço, prazo ou nível de serviço antes da proposta.

## Primeiro passo

Peça uma [avaliação técnica](https://voz.debuga.ai/#formulario) ou experimente antes o [simulador](https://voz.debuga.ai/#simulador) no navegador.
