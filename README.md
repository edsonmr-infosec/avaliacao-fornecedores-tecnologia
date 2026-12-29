# Avaliação de fornecedores de tecnologia

**Seu fornecedor foi aprovado. E depois?**

Projeto de **Edson Marques Rodrigues**: uma ferramenta em Excel para avaliar, com base em documentos, o risco de contratar um fornecedor de tecnologia. Ela cobre segurança da informação, privacidade e continuidade do serviço.

Esta página mostra o problema, o funcionamento em linhas gerais, um exemplo e como a ferramenta foi testada. A planilha e as regras de cálculo não são públicas.

> Todos os fornecedores usados são fictícios. A ferramenta ainda não foi usada em uma empresa real.

## O problema

Em um levantamento do Banco Central com 1.365 instituições, 76% disseram avaliar o prestador antes de contratar. Só 42% disseram avaliar periodicamente os riscos de cada um, especialmente o cibernético.

Os dados são do primeiro semestre de 2026, declarados pelas próprias instituições, e valem para o setor financeiro. Fonte: [Relatório de Estabilidade Financeira, outubro de 2026](https://www.bcb.gov.br/content/publicacoes/ref/202610/RELESTAB202610-refPub.pdf), páginas 86 e 87.

## Como funciona

![Método em cinco etapas: importância do serviço, perguntas, evidências, parecer (favorável, favorável condicionado, inconclusivo ou desfavorável) e acompanhamento, com volta ao início.](imagens/infografico-metodo.png)

1. **Entender a importância do serviço.** Quanto a empresa depende dele e o que o fornecedor acessa.
2. **Perguntar na medida certa.** As avaliações têm de 7 a 34 perguntas, conforme o serviço.
3. **Separar o que o fornecedor diz do que ele comprova.** Responder "sim" não basta.
4. **Chegar a um parecer.** Favorável, favorável condicionado, inconclusivo ou desfavorável.
5. **Acompanhar.** Cada condição tem responsável e prazo, e a avaliação tem data para ser refeita.

Três ideias orientam o método:

- **Falta de prova não é prova de falha.** Sem uma evidência essencial, o parecer é inconclusivo.
- **Boa evidência não torna o serviço menos importante.** Ela só mostra que o risco está mais bem controlado.
- **A ferramenta recomenda, e uma pessoa decide.** O analista pode discordar, desde que justifique, e o cálculo original continua registrado.

## Exemplo

![Resumo da avaliação de um serviço fictício de cofre de senhas. Importância alta, 34 perguntas aplicadas e dois pontos a resolver: teste de restauração do backup e prova da revisão de acessos. Parecer recomendado: favorável condicionado.](imagens/exemplo-avaliacao.png)

O fornecedor atende quase tudo, mas duas falhas importam. Ele não testa se consegue recuperar os dados e não comprovou que revisa os acessos da própria equipe. Como aceitou corrigir as duas antes de o serviço começar, o parecer é favorável, com condições.

A restauração é uma falha confirmada, não uma falta de prova. Já a prova da revisão de acessos é importante, mas não essencial no método. Por isso o parecer não fica inconclusivo.

## Como é a planilha

Telas de uma versão de exibição, preenchida com casos de teste fictícios. Não representam fornecedores reais.

**Parecer:** o resultado de cada avaliação e o motivo principal.

![Tela de parecer com sete avaliações fictícias: favorável, favorável condicionado, inconclusivo, desfavorável e um caso com erro a corrigir, cada uma com o motivo principal.](imagens/planilha-parecer.png)

**Síntese:** indicadores da documentação avaliada, lacunas por risco e gráficos.

![Tela de síntese com indicadores, contagem de pareceres, lacunas por risco e dois gráficos de barras.](imagens/planilha-sintese.png)

**Tratamentos:** condição, responsável e prazo para as lacunas aceitas.

![Tela de tratamentos com oito lacunas fictícias, mostrando tema, risco, tratamento aceito ou recusado, condição, responsável e prazo.](imagens/planilha-tratamentos.png)

## Como foi testada

| Teste | Resultado |
|---|---|
| Verificações automáticas da versão final, no LibreOffice | 107 de 107 |
| Casos de cálculo conferidos no Excel | 43 de 43 |
| Revisão crítica separada, em versão anterior | 14 problemas apontados: 10 confirmados e 4 confirmados em parte |
| Fornecedores criados sem conhecimento do método | Mesmo parecer que eu esperava em 6 de 8 resultados |

Os dois resultados diferentes estão explicados em [Decisões que tomei](#decisões-que-tomei).

### O que deu errado no caminho

- **Uma versão passou em 59 verificações e ainda tinha falhas críticas.** Os testes só confirmavam o que já era esperado. A revisão externa testou situações que ninguém tinha previsto, como informações contraditórias no cadastro.
- **Uma fórmula colada em um campo de texto era executada pelo Excel.** Agora a ferramenta acusa o problema e suspende o parecer. Ela não consegue impedir a execução.
- **Parte das fontes não sustentava o que eu atribuía a elas.** Depois de aprovar a ferramenta, conferi 42 afirmações com os documentos originais, e só 28 estavam bem sustentadas. Corrigi as fontes das demais ou deixei claro que eram escolhas do método. Nenhuma pergunta ou cálculo mudou.

As duas primeiras viraram testes permanentes.

## Limites

- Os testes mostram que a planilha segue o método. Não provam que ele reduz incidentes.
- Ela não substitui auditoria, parecer jurídico, teste técnico ou monitoramento contínuo.
- A versão final não passou por nova revisão externa nem por um especialista independente.

## Referências

O método foi escrito com redação própria e consultou:

- **NIST:** Cybersecurity Framework (CSF) 2.0 e SP 800-53 Rev. 5, sobre segurança e controles; SP 800-161 Rev. 1, SP 1326 e SP 1305, sobre fornecedores; SP 800-30 Rev. 1, sobre riscos; SP 800-34 Rev. 1, sobre contingência.
- **Brasil:** Lei Geral de Proteção de Dados (Lei 13.709/2018); Resoluções CD/ANPD 15/2024 e 19/2024; guia da ANPD sobre agentes de tratamento e encarregado, versão 2.0; orientação da ANPD sobre comunicação de incidentes.

O uso dessas referências não significa certificação, conformidade ou endosso dos órgãos citados.

## Como o projeto foi feito

Sou consultor independente em Segurança da Informação, Governança de TI, GRC e Privacidade, com formação em ISO/IEC 27001, NIST CSF, CIS Controls e DPO (LGPD). Conduzi este projeto em dezembro de 2026, da escolha do problema ao teste final.

### As etapas

| Etapa | O que foi feito |
|---|---|
| 1. Escopo | Delimitei o projeto a fornecedores de tecnologia e a três áreas: segurança, privacidade e continuidade do serviço. Também defini o que ficaria de fora, como avaliação financeira e parecer jurídico |
| 2. Método | As regras foram escritas e aprovadas antes de existir qualquer planilha |
| 3. Respostas esperadas | O resultado de cada caso de teste foi definido antes da construção, para não ajustar a resposta à ferramenta |
| 4. Construção e testes | A planilha foi montada sem macros e testada a cada versão |
| 5. Revisão crítica | Uma revisão separada procurou falhas no método e na planilha |
| 6. Correção | Adotei oito mudanças e todos os testes foram repetidos |
| 7. Casos inéditos | Avaliei fornecedores que não tinham sido usados na construção |
| 8. Teste final | Conferi a versão final no Excel: 43 de 43 casos corretos |

### Decisões que tomei

**Promessa não substitui prova.** Em um dos casos, o fornecedor não comprovava um controle essencial, mas prometia corrigir. Meu parecer inicial foi favorável com condições. A ferramenta respondeu "inconclusivo". Analisei a diferença e mantive a regra: sem a prova, não há base para recomendar.

**Prazo ruim não é o mesmo que recusa.** Em outro caso, a correção só ficaria pronta depois do início do serviço. Eu esperava "desfavorável", e a ferramenta deu "inconclusivo". Mantive o resultado, porque ainda era possível negociar a data. Mas a mensagem não deixava isso claro e foi corrigida: agora ela diz para não contratar naquelas condições.

**Informação contraditória interrompe a avaliação.** A revisão mostrou que o cadastro podia dizer uma coisa e as respostas, outra, sem nenhum aviso. Agora o parecer fica suspenso até alguém resolver a diferença.

**"Não se aplica" precisa de cuidado.** Essa resposta poderia esconder uma falha importante. Passou a ser proibida em alguns temas essenciais e, nos demais, exige o nome de quem conferiu.

### Cuidados com sigilo

Trabalhei só com dados fictícios, sem material de clientes ou empregadores. O método completo, a planilha e os scripts ficam em ambiente privado, com cópia de segurança protegida por senha.

### Uso de IA

Usei IA como ferramenta de desenvolvimento: o Claude para elaborar o método e construir a planilha e os testes, o ChatGPT para a revisão crítica e o Gemini para criar fornecedores fictícios. As decisões acima foram minhas.

## Direitos

© 2026 Edson Marques Rodrigues. Todos os direitos reservados. O conteúdo pode ser lido e citado com a fonte. A planilha, as perguntas, as regras e os scripts não fazem parte deste repositório.
