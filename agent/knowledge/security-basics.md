Fundamentos de Segurança da Informação (security-basics)


1. Vulnerabilidade, Ameaça e Risco

• Vulnerabilidade: Fraqueza ou falha em código, sistema ou configuração que pode ser explorada (ex: SQL sem parametrização ou porta administrativa exposta).
• Ameaça: Agente ou evento com potencial de explorar uma vulnerabilidade e causar dano (ex: atacante automatizado, malware ou erro humano).
• Risco: Probabilidade de uma ameaça explorar uma vulnerabilidade multiplicada pelo impacto causado (Risco = Probabilidade × Impacto).

2. Tríade CIA (Confidencialidade, Integridade e Disponibilidade)

• Confidencialidade: Garantir que apenas pessoas ou sistemas autorizados acessem a informação.
• Integridade: Garantir que os dados não sejam alterados ou destruídos sem autorização.
• Disponibilidade: Garantir que sistemas e dados estejam acessíveis quando necessários.

3. Boas Práticas Defensivas

• Menor Privilégio: Conceder apenas as permissões mínimas necessárias para cada usuário ou serviço.
• Defesa em Profundidade: Aplicar múltiplas camadas de proteção (código, rede, autenticação e monitoramento).
• Validação e Parametrização: Nunca confiar em entradas do usuário; usar Prepared Statements em consultas ao banco.
• Redução da Superfície de Ataque: Fechar portas não utilizadas e manter sistemas atualizados.