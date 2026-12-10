# Compilador Lugosi → Rust (JavaCC)

## Arquivos

- `Lugosi.jj`: compilador (léxico, sintaxe, AST e gerador de Rust)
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

## Estrutura do compilador

1. **Análise léxica/sintática**: é a mesma do trabalho 2 (`analisadorSintatico/Lugosi.jj`), com os mesmos tokens e regras. As recursões à esquerda (VARDECL, SEQCOMANDOS, FUNC, LISTAEXP, LISTAARG) foram reescritas como repetições `( ... )*`. As alternativas que começam com `TOKEN_id` foram fatoradas: o `Comando` lê o `ID` e chama `ComandoId` (atribuição ou chamada), e no `Fator` os parênteses depois do `ID` são opcionais (variável ou chamada).
2. **Tradução dirigida por sintaxe**: foram adicionadas ações semânticas às regras do trabalho 2, e cada produção devolve um nó da AST (`Programa`, `BlocoMain`, `Funcao`, `DeclVar`, `Cmd*`, `Exp*`).
3. **Geração de código** (`GeradorRust`): percorre a AST e grava o `.rs` com o mesmo nome do `.lug`.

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
| `return e;` no `main` | `std::process::exit(e as i32)` |
| literal `2.5E1` | `(2.5E1_f64 as i64)` (truncado, como numa conversão double→int) |

## Observações

- Não tem análise semântica própria. Erros de tipo ou variável não declarada aparecem quando o `rustc` compila o `.rs` gerado.
- Variáveis começam com `0`/`false`, porque o Rust não aceita ler variável não inicializada.
- Toda função precisa terminar com `return`, senão o Rust não compila o código gerado.
- Nomes de variável ou função que são palavras reservadas do Rust (`fn`, `loop`, `match`...) não são tratados.
- O cabeçalho `#![allow(...)]` silencia avisos de estilo do `rustc` (parênteses extras, `mut` desnecessário, nomes em camelCase).
