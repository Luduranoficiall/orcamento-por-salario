# Arquitetura do Orçamento por Salário

## Objetivo e fronteira

Eu mantenho o produto como página estática autossuficiente. O navegador é o ambiente de execução e o localStorage é a única persistência. Não há API, conta, telemetria, fonte externa ou biblioteca. Essa fronteira reduz custo de deploy e deixa claro que eu não recebo o salário do cliente.

## Camadas

1. Núcleo puro entre os marcadores CORE e ENDCORE. Ele conhece regras, validações, cálculo, CSV e serialização, sem acessar DOM ou armazenamento.
2. Adaptador de persistência com chave versionada `luduran.orcamentoPorSalario.v1`.
3. Interface que lê formulários, chama o núcleo e renderiza cartões, leitura e tabela.

## Modelo

O estado contém salário líquido, extras, data opcional do próximo salário, regra, percentuais personalizados e contas. Cada conta tem identificador, nome, valor positivo e dia inteiro de 1 a 31. Eu valido o estado inteiro ao restaurar. JSON quebrado ou estado inválido volta ao estado inicial, sem quebrar a página.

## Cálculos

O total soma salário e extras. Essenciais e reserva são arredondados em centavos. Lazer recebe o restante do total para evitar diferença de centavo entre as três fatias. A diferença da fatia é essenciais menos contas fixas. O valor livre é total menos contas fixas e reserva planejada, e pode ser negativo. Eu não escondo esse sinal.

O ritmo só existe com data futura e valor livre positivo. Eu divido o livre pelos dias de calendário restantes e multiplico o valor diário arredondado por sete. Data passada, data de hoje ou livre negativo geram explicação, nunca teto inventado.

## Segurança e privacidade

A política de segurança de conteúdo bloqueia origens externas por padrão. Nomes de contas entram na tabela por textContent. O CSV usa aspas, dobra aspas internas e neutraliza células iniciadas por sinais de fórmula. LocalStorage não é criptografia e a interface afirma esse limite.

## Acessibilidade e impressão

Eu uso rótulos ligados aos campos, foco visível, região de mensagens com aria-live, contraste preto e dourado e tabela com cabeçalhos. A impressão remove formulários e ações e preserva resumo, leitura e contas.

## Evolução segura

Uma versão futura deve migrar a chave versionada de forma explícita e manter testes do núcleo antes de adicionar sincronização. Conta e servidor mudariam a promessa de privacidade e exigiriam autenticação, política de retenção e revisão LGPD. Eu não adiciono essa complexidade sem necessidade comprovada.

## Verificação

`node tests/test.js` executa o núcleo real extraído do HTML e confere também contratos comerciais e textuais dos arquivos entregues.
