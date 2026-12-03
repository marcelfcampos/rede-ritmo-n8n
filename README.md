 # Rede Ritmo | Automação de Pedidos de Aula Experimental

**Automação de processos • Integração de sistemas • Gestão de leads**

Projeto desenvolvido como avaliação prática de automação de processos, utilizando **n8n, Webhook e Google Sheets**, para simular a operação de captação e gerenciamento de potenciais alunos de uma academia.

---

## 1. Visão geral

A solução automatiza o processo de recebimento, validação, classificação e armazenamento de solicitações de aula experimental da Rede Ritmo, empresa fictícia localizada em Florianópolis — SC.

A partir do preenchimento de um formulário em uma landing page, os dados são enviados ao n8n por meio de um Webhook. O workflow processa as informações, aplica regras de validação, identifica possíveis duplicidades e registra os pedidos automaticamente no Google Sheets.

**Resultado esperado:** reduzir atividades manuais, padronizar informações e organizar os potenciais alunos conforme sua intenção de iniciar as atividades.

## 2. Objetivos do projeto

- Automatizar o recebimento de solicitações de aula experimental.
- Padronizar os dados enviados pelo formulário.
- Validar informações obrigatórias e formatos de contato.
- Identificar e impedir o registro de pedidos duplicados.
- Classificar automaticamente os potenciais alunos.
- Armazenar os registros no Google Sheets.
- Retornar respostas apropriadas ao formulário conforme o resultado do processamento.

## 3. Tecnologias e ferramentas

| Tecnologia | Finalidade |
|---|---|
| **n8n** | Orquestração e automação do workflow |
| **Webhook** | Comunicação e recebimento dos dados via HTTP POST |
| **Google Sheets** | Armazenamento e consulta dos pedidos |
| **Lovable** | Desenvolvimento da landing page e formulário |
| **JSON** | Exportação e portabilidade do workflow |

## 4. Arquitetura e fluxo de automação

O processo foi estruturado em etapas sequenciais:

1. **Recebimento dos dados:** o Webhook recebe a solicitação enviada pelo formulário.
2. **Extração:** os campos recebidos são organizados para processamento.
3. **Padronização:** normalização de nome, e-mail, WhatsApp e demais informações.
4. **Validação:** verificação dos campos obrigatórios, formatos, consentimento e campo honeypot.
5. **Verificação de duplicidade:** consulta ao Google Sheets utilizando WhatsApp e e-mail.
6. **Classificação:** aplicação de regras para identificar o nível de interesse do contato.
7. **Registro:** inclusão dos pedidos válidos na planilha.
8. **Resposta HTTP:** retorno de confirmação ou mensagem de erro ao formulário.

## 5. Regras de classificação dos contatos

A classificação é realizada automaticamente com base na previsão de início informada pelo potencial aluno.

| Intenção de início | Classificação | Prioridade |
|---|---|---|
| Esta semana | 🔥 **Quente** | Alta |
| Este mês | 🟡 **Morno** | Média |
| Pesquisando | 🔵 **Frio** | Baixa |

Essa classificação permite organizar os contatos e facilitar o acompanhamento comercial.

## 6. Validações e tratamento de erros

O workflow implementa regras para garantir maior consistência dos dados recebidos.

**Validações realizadas:**

- Verificação de nome e e-mail.
- Validação do formato do WhatsApp.
- Conferência da unidade e modalidade selecionadas.
- Validação do consentimento.
- Verificação do campo honeypot para identificar possíveis envios automatizados.
- Consulta de registros existentes para identificação de duplicidades.

**Respostas HTTP implementadas:**

| Código | Situação | Comportamento |
|---|---|---|
| `200` | Sucesso | Confirmação do cadastro |
| `400` | Dados inválidos | Retorno de erro de validação |
| `409` | Duplicidade | Aviso de pedido já cadastrado |

## 7. Testes e validação

Foram realizados testes funcionais e de integração para verificar o comportamento do workflow.

| Cenário de teste | Resultado esperado |
|---|---|
| Recebimento de formulário válido | Cadastro processado |
| Padronização dos dados | Informações normalizadas |
| Início previsto para esta semana | Classificação Quente |
| Início previsto para este mês | Classificação Morno |
| Contato em fase de pesquisa | Classificação Frio |
| Dados inválidos ou incompletos | Resposta HTTP 400 |
| Pedido já cadastrado | Resposta HTTP 409 |
| Integração com Google Sheets | Registro dos dados |
| Teste ponta a ponta em produção | Confirmação do cadastro |

## 8. Estrutura do repositório

```text
rede-ritmo-n8n/
│
├── README.md
│
└── projeto-avaliativo-rede-ritmo.json
```

O arquivo JSON contém a exportação do workflow n8n, permitindo sua consulta e importação em outro ambiente, após a configuração das respectivas credenciais e integrações.

## 9. Como importar e executar

1. Faça o download do arquivo `projeto-avaliativo-rede-ritmo.json`.
2. Acesse sua instalação do n8n.
3. Importe o workflow por meio do arquivo JSON.
4. Configure as credenciais de acesso ao Google Sheets.
5. Confira a seleção da planilha e da aba de registros.
6. Configure e ative o Webhook.
7. Atualize a URL de produção na configuração do formulário da landing page.
8. Execute testes para validar a integração.

> **Observação:** o ambiente de destino exige configuração própria das credenciais, permissões e URLs de integração. O arquivo disponibilizado não deve ser considerado uma instalação pronta para execução sem esses ajustes.

## 10. Links de Acesso e Demonstração

- URL do Webhook: https://marcelcampos.app.n8n.cloud/webhook/rede-ritmo
- 🔗 [Landing page]([https://preview--snapshot-submit-studio.lovable.app/?__lovable_receipt=mat_5w6vmbcntd9bnswjvhapwn7g97#diagnostico](https://snapshot-submit-studio.lovable.app/)
- 🔗 [Registro dos dados no Google Sheets](https://docs.google.com/spreadsheets/d/1-7y4H0AZPGukzfduvgYJTFKOdpYYqEj86H5M5t6VX4g/edit?usp=sharing)


## 11. Resultados e aprendizados

O projeto demonstra a aplicação prática de conceitos de:

- Automação de processos com n8n.
- Integração de sistemas por Webhook e HTTP.
- Manipulação e transformação de dados.
- Expressões e condições lógicas.
- Validação de formulários.
- Consulta e armazenamento de dados.
- Tratamento de erros e prevenção de duplicidades.
- Classificação automatizada de potenciais clientes.

A solução integra diferentes ferramentas em um fluxo automatizado, transformando uma solicitação recebida pelo formulário em um registro organizado e classificado.

---

## Autor

**Marcel Ferreira Campos**

Desenvolvimento de soluções digitais, automação de processos e integração de sistemas.

- **GitHub:** [@marcelfcampos](https://github.com/marcelfcampos)
- **Projeto:** [rede-ritmo-n8n](https://github.com/marcelfcampos/rede-ritmo-n8n)

---

*Projeto desenvolvido para fins de avaliação prática, com foco em automação de processos, integração de sistemas e aplicação de lógica de negócios.*
