**Ideia Bus Broker**

### **Plataforma de Cotações Automatizadas de Aluguer de Veículos**

---

## **1\. RESUMO EXECUTIVO**

Plataforma completa que automatiza o processo de cotação e reserva de aluguer de veículos (passageiros e mercadorias), desde o pedido inicial até à confirmação e pagamento final.

**Proposta de Valor:**

* **Para Clientes:** Experiência rápida, transparente e profissional  
* **Para Operadores:** Centralização da gestão através de CRM integrado  
* **Para Administradores:** Controlo total sobre margens e pricing

---

## **2\. FUNCIONALIDADES PRINCIPAIS**

### **2.1 Frontend (Cliente)**

* Formulário web responsivo para pedidos  
* Cálculo automático de preços via IA (3 opções instantâneas)  
* Autenticação simplificada (Google OAuth / Email+Password)  
* Geração automática de proposta em PDF  
* Dashboard pessoal com histórico e tracking de reservas

### **2.2 Backend (Operador \- CRM)**

* Gestão de pedidos com sistema de estados  
* Módulo de Clientes (fichas completas \+ histórico)  
* Módulo de Fornecedores (preços, condições, ativação)  
* Notificações automáticas por email  
* Filtros, pesquisa e ordenação avançada

### **2.3 Administração**

* Upload de tabelas de preços (Excel)  
* Gestão de margens de negócio  
* Monitorização completa do fluxo de negócio

---

## **3\. FLUXOS DE UTILIZADOR**

### **3.1 Jornada do Cliente**

**Fase 1: Pedido**

1. Preenche formulário (origem, destino, datas, tipo de transporte)  
2. Visualiza 3 opções de preço instantaneamente  
3. Seleciona a opção preferida

**Fase 2: Autenticação**  
4\. Cria conta ou faz login (Google/Email) para enviar e guardar proposta  
5\. Recebe proposta profissional em PDF por email

**Fase 3: Acompanhamento**  
6\. Acompanha estado da reserva no dashboard pessoal (login necessário)  
7\. Recebe notificação quando operador confirmar serviço

**Fase 4: Pagamento**  
8\. Recebe email com detalhes de pagamento  
9\. Efetua pagamento online  
10\. Recebe confirmação final e fatura

**Detalhe do form**

Formulário progressivo de 3 etapas com indicação clara de progresso e controlos de navegação.

---

## **Etapa 1: Detalhes da Viagem**

### **Campos**

**Seleção de Datas**

* Data de Início (seletor de data)  
  * Formato: DD/MM/AAAA  
  * Predefinição: Data atual ou selecionada pelo utilizador  
* Data de Fim (seletor de data)  
  * Formato: DD/MM/AAAA  
  * Deve ser posterior à data de início

**Localização**

* Origem (campo de texto com ícone de localização)  
  * Placeholder: "Introduzir origem"  
  * Integração com seletor de localização  
* Destino (campo de texto com ícone de localização)  
  * Placeholder: "Introduzir destino"  
  * Integração com seletor de localização

**Tipo de Transporte** (grupo de botões/alternância)

* Pessoas (selecionado por predefinição)  
* Mercadorias

**Informação de Passageiros**

* Número de Passageiros (campo de texto)  
  * Placeholder: "ex., 4"  
  * Validação numérica  
  * Condicional: Apenas visível quando "Pessoas" está selecionado

**Configuração da Viagem**

* Tipo de Viagem (grupo de botões/alternância)  
  * Ida  
  * Ida e Volta (selecionado por predefinição)

### **Ações**

* Seguinte (botão primário) \- Avança para a Etapa 2

### **Regras de Validação**

* Todos os campos obrigatórios exceto Número de Passageiros (condicional ao tipo de transporte)  
* Data de fim deve ser posterior ou igual à data de início  
* Número de passageiros deve ser um número inteiro positivo

---

## **Etapa 2: Detalhes e Opções do Orçamento**

### **Campos**

**Detalhes da Morada**

* Morada Completa (campo de texto)  
  * Placeholder: "Introduzir morada completa"  
* Cidade (campo de texto)  
  * Placeholder: "ex. Lisboa"  
* Código Postal (campo de texto)  
  * Placeholder: "ex. 1000-001"

**Opções Adicionais**

* Viajarão crianças? (interruptor)  
  * Predefinição: Desligado

**Observações Adicionais**

* Área de texto (campo multilinha)  
  * Placeholder: "ex. Requisitos especiais, necessidades de acessibilidade..."  
  * Campo opcional

### **Opções de Preços (seleção por rádio)**

**Básico \- 450€**

* Etiqueta: "Conforto padrão"  
* Preço apresentado em destaque

**Premium \- 650€** *(Selecionado por predefinição)*

* Etiqueta: "Comodidades a bordo"  
* Contorno destacado para indicar seleção  
* Preço apresentado em destaque

**Luxo \- 950€**

* Etiqueta: "Experiência VIP"  
* Preço apresentado em destaque

### **Ações**

* Voltar (seta de navegação)  
* Prosseguir para Submeter (botão primário) \- Avança para a Etapa 3

### **Regras de Negócio**

* O utilizador deve selecionar uma opção de preço  
* Controlo de autenticação: Mensagem apresentada "Terá de iniciar sessão ou registar-se para submeter o seu pedido."

---

## **Etapa 3: Os Seus Dados**

### **Campos**

**Informação Pessoal/Empresarial**

* Nome / Empresa (campo de texto)  
  * Placeholder: "Introduzir o seu nome ou empresa"  
  * Campo obrigatório  
* NIF / NIPC (campo de texto)  
  * Placeholder: "Introduzir o seu NIF ou NIPC"  
  * Número de identificação fiscal  
  * Campo obrigatório

**Informação de Contacto**

* Email (campo de texto)  
  * Validação em tempo real  
  * Estado de erro: "Email inválido" (contorno vermelho \+ mensagem de erro)  
  * Campo obrigatório  
* Morada (campo de texto)  
  * Placeholder: "Introduzir a sua morada"  
  * Campo obrigatório  
* Telefone (campo de texto)  
  * Placeholder: "Introduzir o seu número de telefone"  
  * Campo obrigatório

**Segurança da Conta**

* Palavra-passe (campo de palavra-passe com alternância de visibilidade)  
  * Placeholder: "Criar uma palavra-passe"  
  * Ícone mostrar/ocultar palavra-passe  
  * Indicador de força em tempo real  
  * Níveis de força: Fraca/Média/Forte  
  * Visual: Barra de progresso mostrando força  
  * Apresentação atual: "Força da palavra-passe: Média"  
  * Campo obrigatório

**Acordo Legal**

* Caixa de verificação Termos e Condições  
  * Texto: "Concordo com os Termos e Condições."  
  * "Termos e Condições" com hiperligação  
  * Campo obrigatório

### **Ações**

* Voltar (seta de navegação)  
* Pedir Orçamento e Criar Conta (botão primário)

### **Regras de Validação**

* Todos os campos obrigatórios  
* Validação de formato de email  
* Requisito de força da palavra-passe (mínimo Média)  
* Termos e Condições devem estar assinalados  
* Feedback de validação em tempo real no campo de email  
* Formulário não pode ser submetido até todas as validações passarem

---

## **Requisitos Técnicos do form**

### **Indicação de Progresso**

* Barra de progresso visual mostrando 3 etapas  
* Etapa atual destacada  
* Números das etapas apresentados: "Etapa X de 3"

### **Navegação**

* Botão Voltar disponível nas Etapas 2 e 3  
* Estado do formulário preservado ao navegar entre etapas  
* Botão de ação primária muda por etapa

### **Tratamento de Erros**

* Validação em tempo real para email  
* Estados visuais de erro (contornos vermelhos)  
* Mensagens de erro claras  
* Prevenir submissão se a validação falhar

### **Persistência de Dados**

* Guardar dados do formulário entre etapas  
* Manter seleções quando o utilizador navega para trás

### **Considerações de Design Responsivo**

* Campos do formulário empilhados verticalmente  
* Áreas de toque adequadas para dispositivos móveis  
* Interruptores e botões otimizados para toque  
* Seletores de data compatíveis com dispositivos móveis

---

## **Funcionalidades Principais do form**

1. **Divulgação Progressiva**: Formulário complexo dividido em etapas geríveis  
2. **Feedback Visual**: Indicação clara de progresso e estados selecionados  
3. **Validação**: Feedback em tempo real nos campos críticos  
4. **Opções Flexíveis**: Múltiplos tipos de transporte e níveis de serviço  
5. **Integração de Autenticação**: Criação de conta combinada com pedido de orçamento  
6. **Acessibilidade**: Seletores de localização, alternâncias de visibilidade, etiquetas claras

---

### **3.2 Jornada do Operador**

**Fase 1: Receção**

1. Recebe notificação de nova reserva  
2. Acede ao CRM e visualiza reserva destacada (verde)

**Fase 2: Validação**  
3\. Analisa detalhes completos (cliente, percurso, datas, valor, fornecedores)  
4\. Contacta fornecedores e negocia condições

**Fase 3: Confirmação**  
5\. Atualiza estado para "Confirmado" no CRM  
6\. Sistema envia automaticamente email ao cliente com guia de pagamento

**Fase 4: Finalização**  
7\. Após pagamento, fornecedor é notificado  
8\. Sistema emite fatura automaticamente 9\. Estado atualiza para "Pago"

---

### **3.3 Jornada do Administrador**

1. Acede ao backend administrativo  
2. Faz upload de tabelas de preços e margens (Excel)  
3. Atualiza condições de fornecedores  
4. Monitoriza KPIs e fluxo de negócio via CRM

---

## **4\. ARQUITETURA DO SISTEMA**

### **4.1 Motor de Processamento**

**Input:**

* Dados do formulário do cliente

**Processamento:**

1. Registo na Base de Dados (cliente \+ reserva)  
2. Consulta tabela de serviços e fornecedores  
3. Cálculo de preços via IA (considera condições empresa \+ fornecedores)  
4. Atualização da BD com serviço e valor

**Output:**  
5\. Geração de proposta em PDF  
6\. Envio automático por email

---

### **4.2 Módulos do CRM**

#### **A) Gestão de Pedidos**

* Visualização e alteração de estados  
* Lista de fornecedores por reserva  
* Filtros e pesquisa avançada  
* Adição/remoção de fornecedores  
* Edição de preços  
* Envio automático de confirmações

#### **B) Gestão de Clientes**

* Ficha completa (dados pessoais \+ condições)  
* Edição de informações  
* Histórico de serviços  
* Valor total gasto

#### **C) Gestão de Fornecedores**

* Lista completa de fornecedores  
* Edição de condições e preços  
* Ativação/desativação  
* Associação a pedidos específicos  
* Upload em bulk via Excel

---

## **5\. SISTEMA DE ESTADOS**

### **Fluxo de Estados dos Pedidos:**

RESERVA → CONFIRMADO → PAGO → EXECUTADO

**RESERVA**

* Trigger: Pedido submetido pelo cliente via website  
* Ação: Notificação enviada ao operador

**CONFIRMADO**

* Trigger: Operador valida condições e fornecedor  
* Ação: Email automático ao cliente com dados de pagamento

**PAGO**

* Trigger: Confirmação de pagamento  
* Ação: Notificação ao fornecedor \+ Emissão de fatura

**EXECUTADO**

* Trigger: Serviço concluído  
* Ação: Atualização no histórico do cliente

---

## **6\. INTEGRAÇÕES NECESSÁRIAS**

* **Autenticação:** Google OAuth, Email/Password  
* **Pagamentos:** Gateway de pagamento online  
* **Email:** Sistema de envio automático (transacional)  
* **IA:** Motor de cálculo de preços  
* **Storage:** Geração e armazenamento de PDFs  
* **Import/Export:** Upload de Excel (fornecedores, preços)

