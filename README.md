# Orçamento por Salário Luduranoficiall

Eu criei este produto para responder uma pergunta concreta no dia do pagamento: quanto do salário líquido já tem destino, quanto vai para a reserva e quanto realmente fica livre.

Produto digital a partir de R$ 67, from US$ 14, desde € 12. Eu atendo direto no WhatsApp em https://wa.me/5512996262600 e emito Nota Fiscal pelo CNPJ 65.222.435/0001-26.

## O que eu entrego

- Salário líquido e extras do ciclo.
- Regras 50/30/20 e 60/20/20.
- Regra personalizada aceita somente quando os três percentuais somam 100%.
- Contas fixas com nome, valor e dia de vencimento, com edição e exclusão.
- Comparação direta entre contas fixas e fatia essencial.
- Reserva planejada e valor livre após contas fixas e reserva.
- Teto médio por dia e por semana quando existe data futura e valor livre positivo.
- Exportação CSV protegida contra fórmula em planilha e impressão ou PDF pelo navegador.
- Layout responsivo, foco visível, rótulos acessíveis e política de segurança de conteúdo restritiva.

## Dados e limites

Eu salvo tudo no localStorage do navegador. Não existe servidor, cadastro ou criptografia neste produto. Outra pessoa com acesso ao mesmo navegador pode ver os dados, e a limpeza do navegador pode apagá-los. Eu não prometo sobra, rendimento ou resultado financeiro. O cálculo depende dos valores informados.

## Como eu testo

Execute `node tests/test.js`. A suíte extrai o núcleo puro do HTML e verifica regras, soma de 100%, contas fixas, valor livre negativo, ritmo, persistência, validações, CSV, preço, WhatsApp e ausência de travessões.

## Tecnologia

HTML, CSS e JavaScript puros em um arquivo, sem dependência externa. A decisão e os contratos estão em `docs/arquitetura.md`.

Lucas Soares Duran, fundador da Luduranoficiall. Empresa de São José dos Campos, 100% home office, atendendo todo o Brasil.
