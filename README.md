# Máquina de Turing (Unário)

**Disciplina:** Linguagens Formais e Autômatos
**Professor:** Allanyo Antonio Silva Santos
**Equipe:** Anderson Vicente de Freitas, André Hércules, Carlos Eduardo da Silva Santos, Carlos Eduardo Vilela Frota

A documentação completa (tuplas formais, diagramas, tabelas de transição e testes) está em `Documentacao - Máquina de Turing.pdf`.

Implementação em C de uma Máquina de Turing de fita única que executa duas operações sobre números em **notação unária** (o número `n` é escrito como `n` símbolos `1`, por exemplo `111` = 3):

1. **Adição** – `11+111` resulta em `11111` (2 + 3 = 5).
2. **Duplicação** – `111` resulta em `111111` (3 x 2 = 6).

Existe **uma única máquina**, a de adição. A duplicação aproveita essa mesma máquina: o número `n` é transformado na entrada `n+n` e somado consigo mesmo.

A cada passo, o programa mostra a fita, a posição do cabeçote, o estado atual e o número de passos.

---

## 1. Conceitos básicos

Uma Máquina de Turing tem uma **fita** de células (as vazias contêm `B`), um **cabeçote** que lê e escreve uma célula por vez e se move para a esquerda (`L`) ou direita (`R`), e um conjunto de **estados**, começando em `q0` e terminando em `qf`. Cada regra de transição tem a forma:

```
(estado atual, símbolo lido) -> (símbolo a escrever, movimento, próximo estado)
```

A máquina aplica regras até chegar a `qf` ou até não haver regra para a situação atual (erro).

---

## 2. Como compilar e executar

### Requisitos

- Um compilador C (GCC, Clang ou MSVC). Nenhuma biblioteca externa é necessária, apenas a biblioteca padrão (`stdio.h`, `stdlib.h`, `string.h`).

### Linux / macOS

```bash
gcc -Wall -o maquina MaquinaTuring.c
./maquina
```

### Windows (MinGW / GCC)

```bat
gcc -Wall -o maquina.exe MaquinaTuring.c
maquina.exe
```

### Windows (Visual Studio – Developer Command Prompt)

```bat
cl MaquinaTuring.c /Fe:maquina.exe
maquina.exe
```

O compilador da Microsoft emite o aviso C4996 para `scanf`, `strcpy` e `strcat`. Em projetos do Visual Studio com a opção *SDL checks* ativada, esse aviso vira erro; nesse caso, compile com `/D _CRT_SECURE_NO_WARNINGS` ou desative a opção nas propriedades do projeto.

### Execução não interativa

Como o programa lê da entrada padrão, é possível fornecer as respostas diretamente:

```bash
printf '1\n11+111\n' | ./maquina     # adição 2 + 3
printf '2\n111\n'    | ./maquina     # duplicação de 3
```

---

## 3. Como usar

Escolha a operação no menu e digite a entrada:

| Opção | Operação   | Entrada aceita                                  | Exemplo  | Resultado |
|-------|------------|-------------------------------------------------|----------|-----------|
| `1`   | Adição     | Apenas `1` e exatamente um `+`, até 498 caracteres | `11+111` | `11111`   |
| `2`   | Duplicação | Apenas `1`, de 1 a 248 símbolos                 | `111`    | `111111`  |

Exemplo de execução (duplicação de `11`, primeiros e últimos passos). Repare que a fita já começa com `11+11`:

```
SIMULADOR DE MAQUINA DE TURING (UNARIO)
1 - Adicao unaria (ex: 11+111)
2 - Duplicacao unaria (ex: 111)
Escolha uma opcao: 2
Digite o numero em unario (apenas 1): 11

--- EXECUCAO DA MAQUINA ---

Fita: B 1 1 + 1 1 B
        ^
Estado atual: q0
Passos: 0

...

Fita: B 1 1 1 1 B B
                  ^
Estado atual: qf
Passos: 7

Maquina finalizada!

Resultado: 1111
```

O `^` indica a posição do cabeçote.

---

## 4. Arquitetura do código

- **`Transicao`**: guarda uma regra (estado, símbolo lido, símbolo escrito, movimento, próximo estado). As regras ficam no vetor global `transicoes`.
- **`MaquinaTuring`**: guarda a fita (`TAM = 500` células), a posição do cabeçote, o estado atual e o contador de passos.

| Função                                            | Responsabilidade                                                          |
|---------------------------------------------------|---------------------------------------------------------------------------|
| `configurarAdicao()`                              | Cadastra as 5 regras da máquina de adição via `adicionar()`.              |
| `validarEntrada()` / `validarEntradaDuplicacao()` | Verificam o formato e o tamanho da entrada.                               |
| `inicializar()`                                   | Preenche a fita com `B` e copia a entrada a partir da posição 1.          |
| `executarPasso()`                                 | Busca a regra, escreve, troca de estado e move o cabeçote.                |
| `executarMaquina()`                               | Repete os passos até `qf` ou erro, exibindo a fita com `mostrarFita()`.   |
| `mostrarResultado()`                              | Imprime todos os `1` que restaram na fita.                                |
| `main()`                                          | Mostra o menu e, na duplicação, monta a entrada `n+n` com `strcat`.       |

A posição 0 da fita fica sempre com `B`:

```
Posição:  0   1   2   3   4   5
Fita:     B   1   1   +   1   B
              ^ cabeçote inicia aqui, em q0
```

### Fluxo de execução

```mermaid
flowchart TD
    A([Início]) --> B[Exibe menu]
    B --> C{Opção válida?}
    C -- Não --> X1[Opcao invalida!] --> Z([Fim])
    C -- 1 --> D[Lê entrada da adição]
    C -- 2 --> E[Lê entrada da duplicação]
    D --> D1{validarEntrada}
    E --> E1{validarEntradaDuplicacao}
    D1 -- inválida --> X2[Entrada invalida!] --> Z
    E1 -- inválida --> X2
    E1 -- válida --> G[Monta a entrada n+n]
    D1 -- válida --> F[configurarAdicao]
    G --> F
    F --> H[inicializar fita]
    H --> I[mostrarFita]
    I --> J{estado == qf?}
    J -- Sim --> K[Maquina finalizada!] --> L[mostrarResultado] --> Z
    J -- Não --> M{Existe transição?}
    M -- Não --> X3[Erro: nenhuma transicao encontrada!] --> Z
    M -- Sim --> N[executarPasso] --> I
```

---

## 5. A máquina de adição

**Ideia:** trocar o `+` por `1` (a fita fica com um `1` a mais) e apagar o último `1` para compensar.

```
11+111  ->  111111  ->  11111      (2 + 3 = 5)
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q0
    q0 --> q0: 1 / 1, R
    q0 --> q1: + / 1, R
    q1 --> q1: 1 / 1, R
    q1 --> q2: B / B, L
    q2 --> qf: 1 / B, R
    qf --> [*]
```

Notação das setas: `lido / escrito, movimento`.

| Estado | Lê  | Escreve | Move | Próximo | Função                         |
|--------|-----|---------|------|---------|--------------------------------|
| `q0`   | `1` | `1`     | R    | `q0`    | Percorre o primeiro número     |
| `q0`   | `+` | `1`     | R    | `q1`    | Troca `+` por `1`              |
| `q1`   | `1` | `1`     | R    | `q1`    | Percorre o segundo número      |
| `q1`   | `B` | `B`     | L    | `q2`    | Chegou ao fim, volta uma casa  |
| `q2`   | `1` | `B`     | R    | `qf`    | Apaga o último `1`             |

A máquina percorre a fita uma única vez: para uma entrada de `m` caracteres, executa **m + 2 passos**. Exemplo: `11+111` leva 8 passos.

---

## 6. Duplicação

Como `2n = n + n`, a duplicação não tem máquina própria. Depois de validar a entrada, o `main()` monta a entrada da adição concatenando o número, um `+` e o número de novo:

```
Entrada digitada:   111
Entrada na fita:    111+111
Após a adição:      111111      (3 x 2 = 6)
```

A partir daí, a execução é idêntica à da opção 1. Como a entrada na fita tem `2n + 1` caracteres, a duplicação leva **2n + 3 passos**. Exemplos: `1` leva 5 passos, `111` leva 9.

## 7. Testes

Resultados obtidos na execução do programa:

| Operação     | Entrada            | Resultado       | Passos |
|--------------|--------------------|-----------------|--------|
| Adição       | `1+1`              | `11`            | 5      |
| Adição       | `11+111`           | `11111`         | 8      |
| Adição (0+3) | `+111`             | `111`           | 6      |
| Adição (2+0) | `11+`              | `11`            | 5      |
| Adição (0+0) | `+`                | fita vazia (0)  | 3      |
| Duplicação   | `1`                | `11`            | 5      |
| Duplicação   | `111`              | `111111`        | 9      |
| Duplicação   | `1` × 248 (máximo) | `1` × 496       | 499    |

Entradas inválidas são rejeitadas antes da execução, por exemplo `111` (sem `+`) ou `1+1+1` na adição:

```
Entrada invalida! Use apenas 1 e um unico +.
```

Para reproduzir um teste: `printf '1\n+\n' | ./maquina`
