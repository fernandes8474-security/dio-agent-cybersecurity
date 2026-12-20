# 🛡️ DIO Agent — Especialização em Cibersegurança (AppSec & Análise de Vulnerabilidades)

Evolução do **DIO Agent** transformando-o em um mentor de cibersegurança defensiva. Em vez de entregar comandos ou respostas prontas de imediato, o agente conduz a investigação como um profissional de segurança: coleta o contexto do ambiente, avalia **impacto, probabilidade e severidade** e orienta a mitigação passo a passo.

---

## 🎯 Por que esta especialização?
Em cenários reais de segurança da informação, aplicar correções sem entender o ambiente pode gerar indisponibilidade ou mascarar falhas críticas. Esta especialização ensina o agente a agir com método, priorizando a tríade **CIA (Confidencialidade, Integridade e Disponibilidade)** e o raciocínio defensivo.

---

## 📂 Arquivos Criados e Alterados

* **`skills/vulnerability-analysis/SKILL.md`**: Roteiro defensivo que obriga o agente a fazer perguntas de contexto antes de sugerir qualquer comando ou correção.
* **`skills/vulnerability-analysis/README.md`**: Documentação explicativa da skill para humanos.
* **`agent/knowledge/security-basics.md`**: Base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade CIA e boas práticas de segurança.
* **`agent/persona.md`**: Ajuste de comportamento para manter um tom calmo, acolhedor e metódico durante incidentes.
* **`AGENTS.md`**: Registro da nova skill `vulnerability-analysis` na tabela oficial de habilidades do agente.
* **`app.py`**: Arquivo de laboratório criado para testar a detecção de *SQL Injection* e validar a refatoração com consultas parametrizadas.

---

## 🚀 Como Rodar no Harness (Hermes)

1. Clone este repositório e acesse a pasta do projeto pelo terminal:
   ```bash
   git clone https://github.com
   cd dio-agent-cybersecurity
   ```
2. Inicie o Hermes dentro da pasta raiz do projeto (onde está o `AGENTS.md`):
   ```bash
   hermes
   ```
3. Caso utilize a API do Google Gemini, selecione o modelo ativo:
   ```text
   /model gemini-3.5-flash-lite
   ```
4. Descreva um cenário de segurança (ex: código vulnerável ou servidor exposto) e responda às perguntas de contexto do agente.

---

## 📸 Evidências e Testes Práticos

### 1. Identificação de SQL Injection e Técnica MITRE ATT&CK (`app.py`)
O agente analisou o código vulnerável e mapeou a falha para a técnica **T1190 (Exploit Public-Facing Application)** e **CAPEC-66**:
![Análise MITRE ATT&CK](docs/print-01-mitreattack.png.png)

### 2. Correção com Consulta Parametrizada
Refatoração do `app.py` substituindo a concatenação direta de strings por placeholders (`?`):
![Correção do app.py](docs/print-02-correcao-app.png.png)

### 3. Nova Varredura e Validação da Mitigação
Confirmação pelo agente de que a falha de SQL Injection foi devidamente mitigada:
![Validação da mitigação](docs/print-03-validacao-app.png.png)

### 4. Comparação Prática: Cenário de Servidor Ubuntu Exposto

**Antes (sem a skill de análise defensiva):** O agente entregava comandos prontos imediatamente sem conhecer o ambiente:
![Servidor Ubuntu Antes](docs/print-04-ubuntu-antes.png.png)

**Depois (com a skill `vulnerability-analysis` ativa):** O agente leu a skill (`read 1 file · listed skills 1 time`), manteve a calma e fez perguntas de contexto antes de agir:
![Servidor Ubuntu Depois](docs/print-05-ubuntu-depois.png.png)
