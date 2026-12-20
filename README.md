# projetos,

FTP — Tentativas de autenticação:

Resultado simulado:

O serviço FTP respondeu às solicitações de autenticação realizadas durante o cenário de teste. Foram observadas respostas de autenticação inválida para credenciais incorretas.



Análise:

O serviço permitiu tentativas consecutivas de autenticação.

Não foi identificada limitação de tentativas no cenário simulado.

Credenciais fracas representam um risco de acesso não autorizado.

DVWA — Formulário de autenticação:

Resultado simulado:

O formulário web respondeu às tentativas de autenticação inválidas, apresentando mensagens de erro.

No cenário avaliado, não havia mecanismo eficaz de bloqueio após sucessivas tentativas, permitindo a continuidade das solicitações.

Análise:

Ausência de limitação adequada de tentativas.

Possibilidade de automação de solicitações.

Necessidade de implementar controles adicionais de autenticação.

SMB — Password Spraying:

Resultado simulado:

A avaliação demonstrou a importância da proteção das contas disponibilizadas pelo serviço SMB.


Análise:

Exposição de informações de usuários pode facilitar ataques direcionados.

Senhas fracas aumentam o risco de comprometimento.

O monitoramento de eventos de autenticação é fundamental.
Recomendações após os testes:

Com base nos cenários hipotéticos, foram propostas as seguintes medidas:

Aplicar políticas de senhas fortes.

Implementar bloqueio ou limitação progressiva de tentativas.

Monitorar eventos de autenticação malsucedida.

Restringir a enumeração desnecessária de usuários.

Desativar serviços FTP quando não forem necessários.

Utilizar protocolos seguros de transferência.

Implementar alertas para padrões anormais de autenticação.
Conclusão:

Os cenários simulados demonstram como serviços FTP, aplicações web e compartilhamentos SMB podem apresentar riscos quando não possuem controles adequados de autenticação.

O projeto permite compreender a relação entre segurança ofensiva e defensiva, principalmente na identificação de credenciais fracas, análise de respostas dos serviços e proposição de medidas de mitigação.
