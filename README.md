# Modo Piloto Seguros
### Atendimento de seguros por chat com Inteligência Artificial e AWS

A **Modo Piloto Seguros** é uma corretora de seguros **fictícia**, criada como projeto demonstrativo de atendimento digital com Inteligência Artificial e serviços AWS.

Por meio de uma conversa natural, o cliente escreve o que precisa e o assistente virtual interpreta a solicitação, identifica a intenção e direciona o atendimento adequado.

> ⚠️ **Projeto fictício:** a empresa, os clientes, as apólices e todos os dados são demonstrativos. Não informe dados pessoais reais.

## 🚀 Funcionalidades

- 🤖 Atendimento conversacional com Inteligência Artificial.
- 📄 Segunda via do boleto do prêmio.
- 🛡️ Consulta da apólice: vigência, coberturas e parcelas.
- 👩‍💻 Atendimento humano.
- ⭐ Avaliação da experiência de atendimento.

## 🛡️ Seguros da demonstração

| Seguro | Dados trabalhados |
|---|---|
| Auto | Veículo, condutor principal, classe de bônus, coberturas e assistência 24h |
| Vida | Capital segurado, coberturas e beneficiários |
| Residencial | Imóvel, coberturas (incêndio, danos elétricos e outras) e assistência 24h |

## 🧠 Inteligência Artificial

O projeto usa o **Amazon Lex** para interpretar mensagens em linguagem natural e identificar as intenções (*Intents*) dos usuários.

Exemplos de solicitações:
- "Quero a segunda via do boleto do meu seguro."
- "Quando vence a minha apólice?"
- "Quero falar com um atendente."

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5, CSS3 e JavaScript | Interface web |
| Amazon Connect | Atendimento digital por chat |
| Amazon Lex | Interpretação de linguagem natural |
| AWS Lambda | Lógica de negócio |
| Supabase | Banco de dados |
| Amazon SES | Envio de e-mails |

## 🏗️ Arquitetura da solução

```text
       CLIENTE
          |
          v
 SITE MODO PILOTO SEGUROS
          |
          v
   AMAZON CONNECT
          |
          v
      AMAZON LEX
          |
          v
      AWS LAMBDA
        /     \
       v       v
  SUPABASE  AMAZON SES
```

*Diagrama conceitual da solução.*

## 🧪 Como testar

1. Acesse a página de demonstração (https://dayanepereiracosta.github.io/site-modo-piloto-seguros/).
2. Clique no ícone de chat no canto inferior direito.
3. Inicie uma conversa.
4. Escreva sua solicitação em linguagem natural.
5. Explore as opções de atendimento.

Use somente dados fictícios durante os testes.

## 🎯 Objetivo do projeto

Explorar a integração entre desenvolvimento web, Inteligência Artificial e computação em nuvem, aplicando conceitos de:

- Processamento de linguagem natural (NLP).
- Automação de processos.
- Arquitetura Serverless.
- Integração entre serviços AWS.
- Experiência do usuário (UX).

---
## 👩‍💻 Autoria

Desenvolvido por **Dayane Pereira Costa**, estudante de Análise e Desenvolvimento de Sistemas, como projeto de portfólio.
