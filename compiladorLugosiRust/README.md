# Compilador Lugosi → Rust (JavaCC)

## Arquivos

- `Lugosi.jj`: compilador completo (léxico, sintaxe, AST, análise semântica, gerador de Rust)
- `exemplo1.lug`: fatorial recursivo, Fibonacci, MDC, primos, potência, tabuada
- `exemplo2.lug`: Collatz, recursão mútua (`ehPar`/`ehImpar`), palíndromos, soma de dígitos, função sem parâmetros, `return` no `main`

## Como usar

```sh
javacc Lugosi.jj
javac -encoding UTF-8 *.java
java Lugosi exemplo1.lug          # gera exemplo1.rs
rustc exemplo1.rs                 # gera o executável
./exemplo1
```

Também dá para informar o nome da saída (`java Lugosi prog.lug saida.rs`). A opção `--ast` imprime a árvore sintática abstrata antes de gerar o código.

## Estrutura do compilador

1. **Análise léxica/sintática**: tokens e regras seguem a especificação. As recursões à esquerda (VARDECL, SEQCOMANDOS, FUNC, LISTAEXP, LISTAARG) foram reescritas como repetições `( ... )*`, porque o JavaCC é LL. Onde as alternativas começam com `TOKEN_id` (atribuição × chamada, variável × chamada), a escolha é feita com `LOOKAHEAD(2)`.
2. **Tradução dirigida por sintaxe**: cada produção devolve um nó da AST (`Programa`, `BlocoMain`, `Funcao`, `DeclVar`, `Cmd*`, `Exp*`).
3. **Análise semântica** (`Semantico`): verifica variáveis não declaradas ou duplicadas, funções inexistentes, número e tipo dos argumentos, tipo das atribuições, das condições, dos operadores e dos `return`. Se houver erro, nenhum código é gerado.
4. **Geração de código** (`GeradorRust`): percorre a AST e escreve o `.rs`.

## Mapeamento Lugosi → Rust

| Lugosi | Rust |
|---|---|
| `int` / `bool` | `i64` / `bool` |
| `var int x;` | `let mut x: i64 = 0;` |
| parâmetro `int a` | `mut a: i64` (Lugosi permite atribuir a parâmetros) |
| `while (c) do { ... };` | `while c { ... }` |
| `do { ... } while (c);` | `loop { ...; if !c { break; } }` |
| `print(e);` | `println!("{}", e);` |
| `f(a);` (comando) | `f(a);` (valor descartado) |
| `return e;` em função | `return e;` |
| `return e;` no `main` | `std::process::exit(e)` se `e` é int |
| literal `2.5E1` | `(2.5E1_f64 as i64)` (truncado, como numa conversão double→int) |

## Decisões de projeto

- Variáveis começam com `0`/`false`, porque o Rust não aceita ler variável não inicializada.
- Identificadores que são palavras reservadas do Rust (`fn`, `loop`, `match`, `None`...) recebem `_` no final. Nenhum identificador Lugosi termina em `_`, então isso nunca causa colisão.
- Uma variável não pode ter o nome de uma função, porque no Rust a variável local esconderia a função.
- Se uma função chegar ao fim sem executar `return`, o programa gerado termina com `panic!` e uma mensagem clara.
- O cabeçalho `#![allow(...)]` silencia avisos de estilo do `rustc` (parênteses extras, `mut` desnecessário, nomes em camelCase).
