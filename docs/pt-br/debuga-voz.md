[English](../en/debuga-voz.md) · [Voltar ao README](../../README.pt-BR.md)

# Debuga Voz: recursos e estágios

O Debuga Voz é uma central telefônica empresarial baseada em Asterisk, com IA opcional e implantação assistida depois de uma avaliação técnica. O site do produto é [voz.debuga.ai](https://voz.debuga.ai).

Onde ele está hoje, segundo a Sperry Tecnologia:

<img src="../../assets/status/proven-pt.svg" height="22" align="absmiddle" alt="Comprovado em piloto:" /> Ramais, chamadas internas e áudio nos dois sentidos, em piloto real.<br />
<img src="../../assets/status/proven-pt.svg" height="22" align="absmiddle" alt="Comprovado em piloto:" /> Atendimento com IA, no nosso piloto interno: a atendente por voz atende em português, identifica quem liga (empresa, escritório ou pessoa) e direciona a ligação para o ramal certo. Ainda não está à venda.

**Comprovado em piloto** vale só para ramais, chamadas internas e áudio nos dois sentidos nessas chamadas, e para o atendimento com IA no nosso piloto interno: atender, identificar quem liga (empresa, escritório ou pessoa) e direcionar a ligação para um ramal. Nenhum outro recurso tem esse rótulo. Nada está aberto para contratação ou assinatura.

O site do produto rotula o Debuga Voz como em laboratório e como produto em desenvolvimento. Segundo o site:

- Nada atende clientes ainda. A entrada pela operadora e a passagem para a equipe estão em validação.
- O serviço operacional ainda não foi homologado, e a contratação não está liberada. A implantação comercial depende de homologação.
- A central funciona com ou sem IA. A empresa escolhe se a IA atende primeiro ou se a ligação vai direto aos ramais, e a escolha vale para a central inteira.

## Como ler os estágios

As tabelas abaixo listam os recursos e o estágio de cada um. Os estágios são os que o site do produto publica na seção "Para a equipe de TI", lida em 18 de novembro de 2026. Nenhum recurso aparece em estágio mais avançado do que a fonte diz.

<img src="../../assets/status/proven-pt.svg" height="22" align="absmiddle" alt="Comprovado em piloto:" /> Funcionou em uso real controlado. Não é oferta comercial.<br />
<img src="../../assets/status/lab-pt.svg" height="22" align="absmiddle" alt="Em laboratório:" /> Funciona em ambiente interno de teste.<br />
<img src="../../assets/status/validation-pt.svg" height="22" align="absmiddle" alt="Em validação:" /> Construído, ainda sendo conferido antes de qualquer uso real.<br />
<img src="../../assets/status/development-pt.svg" height="22" align="absmiddle" alt="Em desenvolvimento:" /> Sendo construído. Não pode ser usado.<br />
<img src="../../assets/status/planned-pt.svg" height="22" align="absmiddle" alt="Planejado:" /> Direção declarada, sem data.<br />
<img src="../../assets/status/notoffered-pt.svg" height="22" align="absmiddle" alt="Não oferecido hoje:" /> O produto não tem esse recurso hoje.

Em três linhas, ramais SIP, atendente por voz e passagem da IA para a equipe, o rótulo do site e a declaração da Sperry Tecnologia são diferentes. As duas aparecem, cada uma com a sua fonte. Todos os rótulos estão definidos em [Rótulos de estado](status-labels.md).

## Recursos por categoria

### Ramais e aparelhos

| Recurso | Estágio |
|---|---|
| Ramais SIP | **Em laboratório** no site do produto. **Comprovado em piloto** segundo a Sperry Tecnologia, junto com chamadas internas e áudio nos dois sentidos. |
| Aparelhos e softphones, avaliados caso a caso | **Em validação** |
| Presença (BLF) | **Não oferecido hoje** |

Segundo o site do produto, a compatibilidade de aparelhos é registrada por modelo e versão testados, nunca por marca. Não existe lista pública de modelos homologados.

### Rotas e horários

| Recurso | Estágio |
|---|---|
| Horários e feriados | **Em laboratório** |
| Contingência quando ninguém atende | **Em laboratório** |
| Rotas de entrada | **Em validação** |
| Ligações para fora | A central não faz, por padrão |
| Menu por teclas (URA) | **Não oferecido hoje** |

### Filas e grupos

| Recurso | Estágio |
|---|---|
| Grupos de toque em sequência ou simultâneos | **Em laboratório** |
| Filas de espera | **Planejado** |

### Atendimento com IA

| Recurso | Estágio |
|---|---|
| Atendente por voz | **Em laboratório** no site do produto. **Comprovado em piloto** no nosso piloto interno, segundo a Sperry Tecnologia. Não está à venda. |
| Central sem IA | **Em laboratório** |
| Voz e instruções pelo painel | **Em validação** |
| Interrupção natural da fala | **Em validação** |
| Chave de IA própria do cliente | **Em validação** |
| Limites de gasto com IA | **Em validação** |
| IA gerenciada pela Sperry | **Planejado** |
| Consulta a sistemas da empresa | **Planejado** |

As demais linhas levam os rótulos do site. O piloto é interno. O lançamento ainda depende de homologação.

Segundo o site do produto, a central sem IA foi provada em laboratório sem chamar provedor externo. A chave de IA do cliente fica só no servidor, cifrada.

### Transferências

| Recurso | Estágio |
|---|---|
| Da IA para a equipe | **Em validação** no site do produto. **Comprovado em piloto** no nosso piloto interno, como transferência para um ramal, segundo a Sperry Tecnologia. |
| Pelo aparelho e assistida | **Não oferecido hoje** |

### Histórico e controle

| Recurso | Estágio |
|---|---|
| Histórico de chamadas | **Em validação** |
| Trilha de auditoria | **Em validação** |
| Isolamento entre empresas | **Em laboratório** |
| Gravação de áudio | **Planejado**. Hoje o sistema não grava. |
| Transcrição | **Planejado**. Hoje o sistema não transcreve. |

### Operadora e números

| Recurso | Estágio |
|---|---|
| Ligações recebidas da operadora (tronco SIP) | **Em validação**. Ainda sem operadora real homologada. |
| Portabilidade de número | **Planejado**, estudada caso a caso. |

## Modelos de entrega

Segundo o [site do produto](https://voz.debuga.ai/#modelos), o Debuga Voz Local é o foco da implantação assistida. O Debuga Voz SaaS está planejado, em preparação, sem data nem disponibilidade prometidas. Nada está liberado para venda, e não há compromisso de disponibilidade, preço ou prazo antes da proposta.

| Tema | Debuga Voz Local | Debuga Voz SaaS |
|---|---|---|
| Onde está | Priorizado, sob avaliação técnica | **Planejado**, sem data |
| Onde fica a central | Na rede do cliente | Na nuvem da Sperry |
| Quem opera | O cliente, com suporte da Sperry | Previsto: a Sperry opera a central |
| Como a IA entra | Opcional: sem IA ou com a chave de IA do próprio cliente (**Em validação**). IA gerenciada pela Sperry: **Planejado** | Igual, quando a modalidade for liberada |
| Tronco SIP | Avaliado caso a caso: próprio ou de parceiro. Ainda sem operadora real homologada | Igual, conforme a disponibilidade |
| Continuidade do número | Avaliada no diagnóstico. Sem promessa de portabilidade nem de prazo | Avaliada na proposta. Sem promessa |
| Se a Internet cair | Pelo desenho, a homologar: ramais, chamadas internas e contingência seguem. A IA não | Quem depende da central na nuvem perde a chamada por ela |
| Ligações para fora | A central não faz, por padrão | A central não faz, por padrão |

O Debuga Voz Local é pensado para quem quer a central dentro da própria rede, para quem já tem PABX ou telefones IP e prefere migrar aos poucos, e para quem tem equipe de TI para cuidar de um servidor. Previsto, depois da avaliação: central instalada no Ubuntu do cliente, em máquina virtual ou servidor. Quem cuida de quê está em [Adoção do Debuga Voz](adoption.md).

## O que ele não faz hoje

Segundo o site do produto:

- Ligações para fora: a central não faz. São bloqueadas por padrão.

<img src="../../assets/status/planned-pt.svg" height="22" align="absmiddle" alt="Planejado:" /> Gravação de áudio. Hoje o sistema não grava.<br />
<img src="../../assets/status/planned-pt.svg" height="22" align="absmiddle" alt="Planejado:" /> Transcrição. Hoje o sistema não guarda transcrição.<br />
<img src="../../assets/status/notoffered-pt.svg" height="22" align="absmiddle" alt="Não oferecido hoje:" /> Menu por teclas (URA).<br />
<img src="../../assets/status/notoffered-pt.svg" height="22" align="absmiddle" alt="Não oferecido hoje:" /> Presença (BLF).<br />
<img src="../../assets/status/notoffered-pt.svg" height="22" align="absmiddle" alt="Não oferecido hoje:" /> Transferência pelo aparelho e assistida.

## De onde vêm estas informações

- **O site do produto.** [voz.debuga.ai](https://voz.debuga.ai), lido em 18 de novembro de 2026. É a fonte dos estágios das tabelas, dos modelos de entrega e da lista do que o produto não faz hoje.
- **A Sperry Tecnologia.** Duas declarações desta página são da empresa: o resultado do piloto (ramais, chamadas internas e áudio nos dois sentidos) e o piloto interno do atendimento com IA (atende, identifica quem liga e direciona a ligação para um ramal).

O site também diz que o produto está em desenvolvimento, que recursos, modalidades e condições podem mudar até o lançamento e que os preços são sob proposta. O código-fonte do Debuga Voz é privado, e não existe repositório público dele.
