## Wiki para a tarefa disciplina Testes de Software

No repositório, adicionei os casos testes para o método "unquote" da classe "StringUtil". A classe está localizada em: "src/main/java/org/jabref/model/strings/StringUtil.java"

### Tabela de cobertura de múltiplas condições

| D | Condição | Situação para True | Situação para False |
|:--:|:--|:--|:--|
| 676 | ```quoted``` | ```quoted == true``` | ```quoted == false``` |
| 677 | ```c != '\n'``` | ```c != '\n'``` | ```c == '\n'``` |
| 681 | ```c == quoteChar``` | ```c == quoteChar``` | ```c != quoteChar``` |
| 684 | ```quoted == false && c != quoteChar``` | ```quoted == false && c != quoteChar``` | ```quoted == true && c == quoteChar``` |

### Casos de teste elaborados

| Caso de teste | Entrada | Saída esperada |
|:--:|:--|:--|
| 1 | ```"", ' '``` | ```""``` |
| 2 | ```"ab::", ':'``` | ```"ab:"``` |
| 3 | ```"ab::", '_'``` | ```"ab::"``` |
| 4 | ```"aaaaaa", 'a'``` | ```"aaa"``` |
| 5 | ```"a", 'a'``` | ```""``` |
| 6 | ```":::a:::", 'a'``` | ``````"::::::"`````` |
| 6 | ```"a:aa:a:a:aa:a:a", 'a'``` | ```":a:::a::"``` |


