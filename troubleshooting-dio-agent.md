
# 🛠️ Histórico de Troubleshooting e Soluções — DIO Agent (Cibersegurança)

Este documento registra todos os desafios técnicos de ambiente, rede, API, configuração de agente e publicação enfrentados durante a evolução do **DIO Agent** no Windows (VS Code + Hermes Agent), servindo como guia de referência e evidência de resolução de problemas reais.

---

## Fase 1: Instalação, Configuração de API e Estruturação do Projeto

### 1. Instalação do Hermes Agent e Ambiente Windows

#### Problema 1.1: Travamento visual durante a instalação no terminal do VS Code
* **Sintoma/Erro:** O comando de instalação (`irm ... | iex`) parecia congelado no terminal integrado do VS Code sem avançar.
* **Causa:** O terminal integrado do VS Code frequentemente congela a atualização visual durante downloads pesados do `Invoke-RestMethod` (`irm`) no PowerShell, além de pausar a execução caso o usuário clique dentro da janela (modo de seleção).
* **Solução:** Cancelar no VS Code (`Ctrl + C`) e executar a instalação diretamente no **PowerShell nativo do Windows** (fora do VS Code), deixando a janela sem cliques até a conclusão.

#### Problema 1.2: URL incompleta no comando de instalação do PowerShell
* **Sintoma/Erro:** Tela cheia de erros em vermelho no PowerShell ao executar `iex (irm https://nousresearch.com)`.
* **Causa:** A URL passada apontava para a página inicial HTML do site em vez do script `.ps1` de instalação, fazendo o PowerShell tentar interpretar código HTML como script.
* **Solução:** Executar o comando com o endereço completo do script oficial de instalação do Hermes.

#### Problema 1.3: Lentidão extrema na instalação de dependências e *build*
* **Sintoma/Erro:** Demora acentuada nas etapas `Installing dependencies` e `Building the hermes command and apps`.
* **Causa:** Extração e compilação simultânea de centenas de pacotes Python/Node.js no Windows, somada à verificação em tempo real do Windows Defender em cada arquivo criado.
* **Solução:** Aguardar a conclusão integral sem interromper o processo e reiniciar o VS Code após a mensagem `[OK] hermes command installed` para atualizar a variável de ambiente `PATH`.

---

### 2. Configuração de Provedor, API Key e Limites (Rate Limit)

#### Problema 2.1: Falha de conexão com o servidor gratuito padrão (`Nous · free tier`)
* **Sintoma/Erro:** `Error: Gateway connection failed; no local fallback` ao iniciar o `hermes` após escolher a opção gratuita sem chave.
* **Causa:** Instabilidade ou indisponibilidade temporária do servidor gratuito da Nous Research (*Nous Portal*), sem nenhum provedor reserva configurado.
* **Solução:** Gerar uma chave de API gratuita no **Google AI Studio** e reconfigurar o provedor via `hermes model` (opção `15. Google` > `2. Gemini API key`).

#### Problema 2.2: Chave de API colada na etapa de seleção numérica
* **Sintoma/Erro:** A chave `AQ.Ab8RN...` foi colada no prompt `Choice [default 1]:` em vez do número da opção.
* **Causa:** O menu interativo do `hermes model` exige primeiro o número do provedor (`15`) antes de abrir o campo específico para a chave.
* **Solução:** Digitar `15` (Google), depois `2` (Gemini API key), colar a chave no campo `GOOGLE_API_KEY:` e confirmar a `Base URL` padrão.

#### Problema 2.3: Esgotamento rápido da cota gratuita (`HTTP 429 Rate Limit`)
* **Sintoma/Erro:** `Gemini HTTP 429 (too_many_requests): Rate limit exceeded for model gemini-3.8-flash (limit: 20 requests per day on Free Tier)`.
* **Causa:** O modelo padrão selecionado (`gemini-3.8-flash`) possui cota gratuita limitada a 20 requisições/dia no Google AI Studio, e o Hermes realiza múltiplas chamadas internas de leitura/escrita a cada turno.
* **Solução:** Migrar para um modelo mais leve com cota diária independente.

---

### 3. Operação no Terminal, Sessões e Gateway no Windows

#### Problema 3.1: Falha ao trocar de modelo dentro da sessão interativa (TUI)
* **Sintoma/Erro:** `Model switch failed (Gateway did not answer session.create)` ao usar `/model` dentro do chat travado.
* **Causa:** A sessão interativa atual estava presa tentando reconectar o modelo antigo que havia atingido o *rate limit*, impedindo o *gateway* interno de gravar a troca.
* **Solução:** Encerrar a interface interativa (`Ctrl + C`) e executar `hermes model` diretamente no terminal limpo (fora do chat).

#### Problema 3.2: Erro de sintaxe no modo rápido (`hermes chat -q`)
* **Sintoma/Erro:** `hermes chat: error: argument -q/--query: expected one argument`.
* **Causa:** O comando `hermes chat -q` foi executado sozinho sem passar o texto da pergunta entre aspas na mesma linha.
* **Solução:** Passar o prompt completo entre aspas na mesma instrução (`hermes chat -q "sua pergunta aqui"`).

#### Problema 3.3: Processo *Gateway* travado em segundo plano no Windows
* **Sintoma/Erro:** `Error: Gateway did not answer session.create` e `Error: Gateway connection timed out; no local fallback` acompanhados de lentidão geral do sistema.
* **Causa:** Após múltiplas falhas de conexão e tentativas de *retry*, o processo servidor interno (`hermes gateway`) ficou preso em segundo plano consumindo memória RAM.
* **Solução:** Encerrar processos presos (`taskkill /F /IM hermes.exe /T`), limpar arquivos temporários e cache DNS (`ipconfig /flushdns`) e **reiniciar o notebook** para liberar a memória RAM.

---

### 4. Estruturação dos Arquivos do Projeto (`dio-agent-main`)

#### Problema 4.1: Criação de `vulnerability-analysis` como arquivo em vez de pasta
* **Sintoma/Erro:** O item `vulnerability-analysis` apareceu como arquivo de texto solto dentro de `skills/`, enquanto `SKILL.md` e `README.md` ficaram na raiz de `skills/`.
* **Causa:** Uso do ícone de "Novo Arquivo" em vez de "Nova Pasta" no explorador do VS Code.
* **Solução:** Excluir o arquivo solto, criar a pasta `skills/vulnerability-analysis/`, mover `SKILL.md` e `README.md` para dentro dela e remover as duplicatas.

#### Problema 4.2: Arquivos `SKILL.md` e `README.md` vazios após reorganização
* **Sintoma/Erro:** Os arquivos dentro de `skills/vulnerability-analysis/` estavam sem conteúdo antes da execução dos testes.
* **Causa:** Os arquivos haviam sido criados antes da inserção do roteiro em Markdown.
* **Solução:** Preencher `SKILL.md` (com metadados `name` e `description`, regras de triagem de contexto e matriz de risco) e `README.md` (documentação da skill), salvando ambos com `Ctrl + S`.

---

## Fase 2: Execução do Agente, Ajustes de Rede e Publicação no GitHub

### 5. Falha na Conexão com o Gateway Local após Reinicialização
* **Sintoma/Erro:** `Error: Gateway connection failed; no local fallback` ao tentar iniciar o Hermes logo após reiniciar o sistema.
* **Causa:** Com a memória ainda sobrecarregada pós-boot, o serviço em segundo plano (gateway) do Hermes não iniciou dentro do tempo limite padrão de 30 segundos.
* **Solução:** Reinicialização direta do serviço pelo terminal com `hermes gateway restart` (`✓ Gateway started via direct spawn`).

### 6. Erro de Timeout na API do Gemini via IPv6 (`WinError 10060`)
* **Sintoma/Erro:** `API failed after 3 retries - Gemini streaming request failed: [Errno 10060] Unknown error`.
* **Causa:** O cliente Python tentava rotear a requisição para `https://googleapis.com` via **IPv6** (falhando no teste `Test-NetConnection -Port 443` com `TcpTestSucceeded : False`), enquanto o **IPv4** respondia normalmente (`curl.exe -4`).
* **Solução:** Limpeza do cache DNS (`ipconfig /flushdns`) e desativação temporária do protocolo **TCP/IPv6** nas propriedades do adaptador Wi-Fi (`Win + R` → `ncpa.cpl`).

### 7. Modelo Gemini Descontinuado (`HTTP 404 NOT_FOUND`)
* **Sintoma/Erro:** `This model models/gemini-2.5-flash-lite is no longer available to new users. Please update your code to use models/gemini-3.5-flash-lite...`
* **Causa:** O modelo legado configurado anteriormente havia sido descontinuado pela API do Google Gemini.
* **Solução:** Atualização do modelo ativo na sessão do Hermes via `/model gemini-3.5-flash-lite`.

### 8. Inversão de Colunas na Tabela do `AGENTS.md`
* **Sintoma:** No cenário do servidor Ubuntu exposto, o agente entregava 6 orientações prontas em vez de fazer perguntas de contexto.
* **Causa:** Na linha 38 do `AGENTS.md`, a coluna de descrição estava invertida com a coluna do caminho da skill (`skills/vulnerability-analysis/SKILL.md`), além de o arquivo não ter sido salvo antes da execução.
* **Solução:** Alinhamento correto das colunas (`Nome | Quando usar | Caminho do arquivo`), remoção de caractere extra (`/`) na linha 40, salvamento (`Ctrl + S`) e reinício do Hermes (`/exit` → `hermes`).

### 9. Tentativa de Upload pelo Terminal sem Git Instalado
* **Sintoma/Erro:** `git : O termo 'git' não é reconhecido como nome de cmdlet, função, arquivo de script ou programa operável.`
* **Causa:** O cliente Git não estava instalado no ambiente Windows ao tentar executar `git init` no terminal do VS Code.
* **Solução:** Criação do repositório público `dio-agent-cybersecurity` diretamente na interface web do GitHub e upload estruturado das pastas (`agent`, `docs`, `skills`) e arquivos via navegador.

### 10. Imagens Quebradas no `README.md` por Extensão Duplicada (`.png.png`)
* **Sintoma:** As evidências visuais apareciam como ícones quebrados na página inicial do GitHub.
* **Causa:** Ao renomear os prints no Windows com extensões ocultas, os arquivos ficaram salvos com extensão dupla (`print-01-mitreattack.png.png`, etc.), divergindo dos links originais no Markdown.
* **Solução:** Inspeção da pasta `docs/` no GitHub e atualização dos caminhos exatos no `README.md` pelo editor web.
