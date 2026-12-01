# Projeto — Portal Camargo Intermediação

**Documento para aprovação do cliente**

| | |
|---|---|
| **Cliente** | Camargo Intermediação — A/C Andrea |
| **Desenvolvedor** | Sigacerto Technology |
| **Versão** | 1.0 |
| **Data** | 01/12/2026 |
| **Status** | Aguardando aprovação |

---

## 1. Objetivo

Criar o portal on-line da **Camargo Intermediação**, empresa de intermediação de renegociação de dívidas para **pessoas físicas (CPF)** e **empresas (CNPJ)**, nos moldes do modelo de negócio do *acordocerto.com.br* (usado aqui apenas como referência de jornada e de funcionalidades, com identidade visual, textos e marca próprios da Camargo).

O portal reúne quatro frentes integradas:

1. **Site institucional e de captação** — apresenta a empresa, explica como funciona a renegociação e conduz o visitante até o atendimento.
2. **Central de consultas CPF e CNPJ** — consultas de crédito, restrições, protestos e situação cadastral, com a mesma tecnologia já em produção no portal **Radar de Empresas** (radardeempresas.com.br).
3. **Assistente virtual com IA** — botão flutuante que tira dúvidas sobre renegociação 24h e transfere o atendimento para a área de vendas quando necessário.
4. **CRM com quadro de cards (Kanban)** — todo contato que chega pelo site, pelo assistente ou pelo botão de WhatsApp é registrado automaticamente como um card para acompanhamento da equipe comercial.

---

## 2. Público-alvo

- **Pessoa física** com dívidas em bancos, financeiras, cartões, varejo, telefonia e outros credores, que quer saber sua situação e negociar com desconto.
- **Empresa (MEI, ME, EPP)** com restrições no CNPJ, protestos ou débitos que impedem crédito e precisa regularizar a situação.
- **Quem quer apenas consultar** a própria situação (ou de um parceiro comercial) antes de negociar.

---

## 3. Jornada do visitante

```
 Visitante chega ao site (Google, redes sociais, indicação)
        │
        ├──► Faz uma CONSULTA do CPF/CNPJ ──► vê o resultado ──► "Quero negociar"
        │
        ├──► Conversa com o ASSISTENTE IA ──► tira dúvidas ──► "Falar com vendas"
        │
        ├──► Preenche o FORMULÁRIO "Quero renegociar"
        │
        └──► Clica no botão do WHATSAPP
                       │
                       ▼
          Card criado automaticamente no CRM (coluna "Novo lead")
                       │
                       ▼
          Equipe comercial atende, negocia e move o card até "Acordo fechado"
```

---

## 4. Escopo funcional

### 4.1 Site institucional

Site responsivo (celular, tablet e computador), com a identidade visual da Camargo Intermediação.

| Página / seção | Conteúdo |
|---|---|
| **Home** | Chamada principal ("Renegocie suas dívidas com quem entende"), campo rápido para CPF/CNPJ, benefícios, como funciona em 3 passos, depoimentos, perguntas frequentes e chamadas para ação |
| **Como funciona** | Passo a passo da intermediação: consulta → análise → proposta → acordo → acompanhamento |
| **Para você (CPF)** | Renegociação para pessoa física, tipos de dívida atendidos, documentos necessários |
| **Para sua empresa (CNPJ)** | Renegociação e regularização para empresas, limpeza de restrições, protestos |
| **Consultas** | Central de consultas CPF e CNPJ (ver item 4.2) |
| **Quem somos** | História, missão, diferenciais, dados da empresa |
| **Dúvidas frequentes** | FAQ sobre renegociação, prazos, segurança, score, Serasa/SPC/Boa Vista |
| **Contato** | Formulário "Quero renegociar", WhatsApp, e-mail, telefone |
| **Política de Privacidade e Termos de Uso** | Conformidade com a LGPD (Lei nº 13.709/2018) e aviso de cookies |

Recursos gerais:

- Botão flutuante de **WhatsApp** em todas as páginas.
- Botão flutuante do **Assistente Virtual IA** em todas as páginas.
- **SEO básico**: títulos, descrições, sitemap, dados estruturados e indexação no Google.
- **Selo de segurança** (HTTPS) e proteção contra robôs nos formulários.
- Integração opcional com **Google Analytics / Meta Pixel** (IDs fornecidos pelo cliente).

### 4.2 Central de consultas CPF e CNPJ

Módulo de consultas baseado na plataforma já em operação no **Radar de Empresas**, reaproveitando as integrações com bases de dados públicas e privadas.

**Funcionamento**

1. O visitante escolhe a consulta e informa o CPF ou CNPJ.
2. Aceita o termo de uso e declara o propósito legítimo da consulta (exigência da LGPD).
3. Paga via **Pix** direto no site.
4. Recebe o resultado em poucos segundos, com relatório em PDF para download.
5. Ao final, é convidado a **negociar com a Camargo** — e o contato vira card no CRM.

**Consultas sugeridas para o lançamento** (lista final e preços definidos em comum acordo com a cliente, conforme a tabela vigente):

| Pessoa física (CPF) | Empresa (CNPJ) |
|---|---|
| Relatório cadastral CPF | Cadastro Pessoa Jurídica – Plus |
| SCPC Net PF (restrições e pendências) | SCPC Net PJ (restrições e pendências) |
| Score de crédito | Score de crédito PJ |
| Protestos SP e Protestos Nacional | Protestos SP e Protestos Nacional |
| SCR – Resumo Banco Central (dívidas bancárias) | Detalhamento negativo (ações, falência, cheques) |
| CADIN (inadimplência com órgãos públicos) | CADIN e Simples Nacional |
| — | **Relatório consolidado de crédito PJ** (vários itens em um único PDF) |

> A plataforma dispõe de mais de 150 consultas em 13 categorias; outras podem ser habilitadas depois, sem nova programação, apenas por configuração.

### 4.3 Assistente virtual com IA (chatbot)

Baseado no modelo de assistente já desenvolvido pela Sigacerto Technology (botão flutuante com janela de conversa).

- **Botão flutuante** no canto da tela, com mensagem de boas-vindas.
- Responde dúvidas sobre **renegociação de dívidas**, funcionamento da Camargo, consultas disponíveis, documentos necessários, prazos e segurança, usando uma **base de conhecimento** escrita e aprovada pela cliente.
- **Não promete descontos, valores ou resultados** — orienta e encaminha para a equipe.
- **Transferência para vendas** quando o visitante pede ou quando o assistente identifica interesse real:
  - **Em horário comercial**: botão "Falar com um especialista", que abre o WhatsApp da área de vendas já com o **resumo da conversa** preenchido.
  - **Fora do horário**: abre um formulário curto (nome e telefone) para retorno da equipe.
- **Todo atendimento transferido gera um card no CRM**, com o resumo da conversa gerado pela IA.
- **Limite de uso**: até **200 interações de IA por mês** (1 interação = 1 mensagem do visitante respondida pela IA). Atingido o limite, o assistente passa a exibir diretamente os botões de WhatsApp e formulário de contato até o início do mês seguinte — o site e o CRM continuam funcionando normalmente.

### 4.4 CRM com quadro de cards (Kanban)

Painel administrativo protegido por login, acessível pelo navegador (computador ou celular).

**Entrada automática de leads** — o card é criado sem digitação manual quando o contato:

| Origem | Como o lead é registrado |
|---|---|
| Formulário "Quero renegociar" | Card criado com nome, telefone, e-mail, CPF/CNPJ e mensagem |
| Assistente virtual IA | Card criado com nome, telefone e **resumo da conversa** |
| Botão de WhatsApp do site | Antes de abrir o WhatsApp, o visitante informa nome e telefone em uma janela rápida; o card é criado e o WhatsApp abre em seguida |
| Pós-consulta CPF/CNPJ | Card criado quando o visitante clica em "Quero negociar" após o resultado |

**Quadro de cards** (colunas iniciais, podem ser renomeadas):

`Novo lead` → `Em atendimento` → `Proposta enviada` → `Aguardando pagamento` → `Acordo fechado` · `Perdido`

**Recursos do CRM**

- Arrastar e soltar cards entre colunas.
- Ficha do lead: dados de contato, origem, tipo (CPF/CNPJ), valor estimado da dívida, credores, histórico e anotações.
- Botão para abrir conversa no WhatsApp direto do card.
- Responsável pelo atendimento e data do próximo retorno.
- Filtros por origem, período, responsável e etapa.
- Indicadores simples: leads por origem, leads por etapa e taxa de conversão.
- Exportação da lista de leads em planilha (CSV).
- Aviso por e-mail a cada novo lead.
- Até **3 usuários** com acesso ao painel.

> **Observação sobre o WhatsApp:** no escopo deste projeto, o registro automático acontece pelos contatos originados no site (botão, formulário, assistente e consultas). O registro automático de conversas iniciadas fora do site — quando a pessoa salva o número e chama direto no aplicativo — exige a **API oficial do WhatsApp Business (Meta)**, com custos próprios cobrados pela Meta, e pode ser orçado como etapa adicional.

---

## 5. Arquitetura e tecnologia

| Camada | Tecnologia |
|---|---|
| Site e painel | React + TypeScript, responsivo |
| Hospedagem | Cloudflare (Pages/Workers) — alta disponibilidade, HTTPS e proteção contra ataques |
| Banco de dados | Cloudflare D1 (leads, cards, usuários, histórico) |
| Arquivos | Cloudflare R2 (relatórios em PDF das consultas) |
| Consultas CPF/CNPJ | Integrações da plataforma Radar de Empresas (APIs de bureaus e bases oficiais) |
| Pagamentos | Pix via Mercado Pago |
| Inteligência artificial | Modelo de linguagem com base de conhecimento própria e fallback automático |
| E-mail | Notificação de novos leads |

**Segurança e LGPD**

- Conexão sempre criptografada (HTTPS).
- Senhas armazenadas com criptografia (hash), acesso ao CRM restrito por login.
- Consentimento e propósito legítimo registrados em cada consulta.
- Dados pessoais usados exclusivamente para o atendimento; política de privacidade publicada.

---

## 6. O que a cliente precisa fornecer

- Logotipo, cores e, se houver, fotos da equipe/escritório.
- Domínio (ex.: `camargointermediacao.com.br`) — registro e renovação por conta da cliente.
- Número de WhatsApp da área de vendas e horário de atendimento.
- E-mail para recebimento dos avisos de novos leads.
- Textos institucionais (ou aprovação dos textos propostos pela Sigacerto).
- Respostas para a base de conhecimento do assistente (perguntas frequentes, regras de atendimento, o que pode e o que não pode ser prometido).
- Dados cadastrais da empresa para a política de privacidade e termos de uso.
- Lista de consultas a disponibilizar e preços de venda.

---

## 7. Cronograma estimado

| Etapa | Entregas | Prazo |
|---|---|---|
| 1. Kick-off e briefing | Recebimento de materiais, definição de textos, cores e consultas | Semana 1 |
| 2. Site institucional | Layout, páginas, WhatsApp, SEO e LGPD | Semanas 1 e 2 |
| 3. CRM Kanban | Painel, quadro de cards, captura automática de leads | Semana 2 |
| 4. Assistente IA | Base de conhecimento, botão flutuante, transferência para vendas | Semana 3 |
| 5. Central de consultas | Integração CPF/CNPJ, Pix, relatórios PDF | Semana 3 |
| 6. Testes e homologação | Validação com a cliente e ajustes do escopo | Semana 4 |
| 7. Publicação | Site no ar no domínio oficial e treinamento de uso do CRM | Semana 4 |

Prazo total estimado: **até 4 semanas** a partir do recebimento dos materiais e do pagamento da 1ª parcela.

---

## 8. Critérios de aceite

- [ ] Site publicado no domínio da cliente, com HTTPS, funcionando em celular e computador.
- [ ] Botão de WhatsApp e botão do assistente IA visíveis em todas as páginas.
- [ ] Assistente responde dúvidas com base no conteúdo aprovado e transfere para vendas.
- [ ] Contatos do formulário, do WhatsApp, do assistente e das consultas aparecem automaticamente como cards no CRM.
- [ ] Cards podem ser movidos entre colunas e editados.
- [ ] Consulta de CPF e de CNPJ realizada com pagamento Pix e relatório disponível.
- [ ] Política de privacidade e termos de uso publicados.
- [ ] Treinamento de uso do CRM realizado.

---

## 9. Fora do escopo

- Aplicativo para celular (Android/iOS) nas lojas.
- Integração com a API oficial do WhatsApp Business e envio em massa de mensagens.
- Integração direta com sistemas de credores (bancos, financeiras) para emissão automática de acordos e boletos.
- Produção de conteúdo contínuo (blog, redes sociais) e gestão de tráfego pago.
- Custos de domínio, de consultas a bureaus e taxas de meios de pagamento.
- Alterações no site ou nas ferramentas após a aprovação — serão analisadas e orçadas à parte.

---

## 10. Investimento (resumo)

| Item | Valor |
|---|---|
| Desenvolvimento do projeto | **R$ 690,00** em 2 parcelas de R$ 345,00 (1ª na assinatura, 2ª em 30 dias) |
| Hospedagem mensal, suporte e IA | **R$ 69,00/mês** — inclui até 200 interações de IA por mês |
| Alterações e novas funcionalidades | Análise prévia e orçamento à parte |

Detalhes e condições na **Proposta Comercial** que acompanha este documento.

---

## 11. Aprovação

Declaro que li e aprovo o escopo descrito neste documento.

| | Cliente | Desenvolvedor |
|---|---|---|
| **Empresa** | Camargo Intermediação | Sigacerto Technology |
| **Nome** | Andrea ______________________ | Ronaldo Schramm |
| **Assinatura** | ______________________________ | ______________________________ |
| **Data** | ____/____/________ | ____/____/________ |
