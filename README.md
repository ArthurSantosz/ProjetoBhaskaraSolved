Erros Identificados e Corrigidos:
1. Cálculo Incorreto do Delta
Erro: Fórmula do delta usando adição em vez de subtração

Correção: Implementação correta da fórmula B² - 4AC

2. Divisão por Zero Não Tratada
Erro: Permitir coeficiente A = 0 sem tratamento

Correção: Validação que lança exceção quando A = 0

3. Divisão por Coeficiente Errado
Erro: Divisão por C em vez de A no cálculo das raízes

Correção: Divisão correta por 2A no denominador

4. Falha no Tratamento de Delta Zero
Erro: Retornava raízes distintas mesmo com delta zero

Correção: Retorno da mesma raiz duplicada quando delta = 0

5. Problema de Precisão Numérica
Erro: Uso de operador ">" em vez de ">=" para raízes reais

Correção: Inclusão do delta zero como raiz real válida

6. Ausência de Tratamento de Exceções
Erro: Programa principal sem tratamento de erros de entrada

Correção: Implementação de try-catch para entradas inválidas

7. Interface Limitada
Erro: Exemplo fixo sem interação com usuário

Correção: Sistema completo de entrada de coeficientes

8. Testes Unitários Corrompidos

Erro: Código de testes com sintaxe inválida e nomes errados

Correção: Suite completa de testes funcionais
Erro: Código de testes com sintaxe inválida e nomes errados

Correção: Suite completa de testes funcionais
