#Rules for Writting TerraME source code

This small report describes some rules to write source code in TerraME. Its main usage is for TerraME developers, but it can also be used by modelers in general or package developers.

1. Source code should use tabs instead of spaces.
2. Source code should be written in english.
3. Source code should not contain any special character such á, ô, or (C).
4. After every comma there should exist an empty space or an end of line. Before the comma, there should not exist any space. This rule has priority over any other rule (such as rule 14).
5. There should not exist empty space before opening a parenthesis. In the same way, there should not exist any empty space before closing parenthesis. The same rule is applied for brackets and braces.
6. Second order functions should use only one indentation, as it adds only one scope. All arguments should be declared in the first line, with the function being the last argument. The last line of the second order function should have ```end)```, in the following way:
```lua
forEachNeighbor(cell, "id", function(cell, neighbor)
    neighbor.value = neighbor.value + 1
end)
```
7. Strings should always be described with double quotes (```"```). Inside of strings, single quotes (```'```) should be used when necessary. For example:
```
customError("Package '"..package.."' is not installed.")
```
8. Todos os operadores de atribuição, lógicos (==, >, <, etc.) ou aritméticos (+, -, *, etc.) devem ter um espaço antes e outro depois. Adicionalmente, é possível ter operadores como o primeiro caracter válido de uma linha, mas nunca como último. Exemplo:
```
expected =  - 0.450 * math.log(cell.distRoads)
            + 0.260 * 1 / cell.distPorts
            - 0.140 * cell.protectedArea
            + 5.313
```
9. Parenthesis inside of ifs should be avoided, using only when necessary. Note that ifs do not require parenthesis in Lua. Small ifs with only one command can be written in only one line. Never use ```else if```, use ```elseif``` instead. Every ```then``` should be written in the same line of the ```if```.
10. Every ```for``` that has an increment of one should ommit the third parameter after ```=```, as it is the default value.
11. Operators ```#```, ```.```, ```..``` and ```:``` não devem ser precedidos ou sucedidos de espaço.
Tabelas com um atributo apenas devem ser escritas em apenas uma linha. Tabela com dois atributos podem ter os dois elementos descritos em uma ou duas linhas. Tabelas com mais atributos devem ter um atributo em cada linha. Uma exceção se aplica quando se tem várias tabelas com os mesmos atributos, onde todas elas podem ser descritas em uma única linha de forma a facilitar a leitura.
Todo ponto-e-vírgula deve ser removido do código.
Não deve haver linha em branco separando os elementos de uma tabela, mesmo quando esta tabela seja a definição de um tipo.
Embora a linguagem aceite, a vírgula após o último elemento da tabela deve ser removida.
Toda linha deve ter até 100 caracteres. Exceções são admitidas quando se tem uma string ou uma operação aritmética grande.
Elementos de tabelas com valor constante não devem ser escritos usando colchetes, e sim o “.”. Assim, os elementos de um switch devem ser descritos sem usar colchetes. Desta forma, o código abaixo:

deve ser substituído por

O código-fonte deve ser todo escrito em inglês, mesmo os comentários.
O código-fonte não deve ter qualquer tipo de acentuação gráfica, cedilha ou qualquer outro caracter especial.
Todo arquivo deve terminar com um final de linha, deixando uma linha em branco.
Todo início de comentário deve ter um espaço após o --.
Depois de uma linha de código que gera um erro, não deve haver nenhum comando antes do end.
Toda vez que existir um end no final de uma linha, a próxima linha tem que ser deixada em branco, a menos que seja outro end. Por exemplo, no caso de um if que termina na mesma linha.
Deixar uma linha em branco deve ser usado apenas ao final de algo importante, e não no começo. Por exemplo, não deve-se colocar uma linha em branco logo após  a primeira linha da declaração de uma função (a menos que ela tenha apenas uma linha) ou entre um comentário e aquilo que o comentário explica. Um exemplo de bom uso é ao final de um forEach que tenha várias linhas de código.
Todo arquivo deverá terminar com uma linha em branco.
