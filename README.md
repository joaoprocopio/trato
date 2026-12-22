# Trato

> Trato é trato.

Trato é a ideia de uma linguagem de programação feita para ser escrita por agentes e revisada por pessoas. Cada função é um trato: diz o que exige, o que garante, o que pode tocar e quanto disso custa. O compilador só aceita o que foi provado.

**Estado:** ideia. Não existe compilador, e a sintaxe abaixo é um rascunho.

## Dores

- **Custo escondido.** Em Rust, a assinatura de uma função não diz se ela aloca memória nem se pode dar panic.
- **Comportamento inserido.** Destrutores rodam no fim do escopo sem aparecer no código.
- **Explicitude sem garantia.** Zig mostra o que acontece, mas ainda permite double free e use-after-free.
- **Efeitos vagos.** Saber que uma função "escreve" não basta. Falta saber em qual arquivo, host ou memória.
- **Código demais para revisar.** Agentes escrevem mais rápido do que uma pessoa consegue ler. A revisão precisa caber na assinatura.

## Princípios

1. **Nunca se paga pelo que não se vê.** Alocação, IO, falha e limpeza aparecem no código.
2. **O compilador rejeita, mas não insere.** Ele pode recusar um programa, nunca acrescentar comportamento a ele.
3. **Nem mais, nem menos.** Os efeitos limitam o que a função toca. O contrato diz o que ela entrega.
4. **Sem autoridade ambiente.** Memória, arquivos, rede, tempo e aleatoriedade só chegam por parâmetro.
5. **Todo recurso é quitado.** Valores são lineares: esquecer de liberar, ou liberar duas vezes, não compila.
6. **Sem panic.** Uma operação que pode falhar exige prova de que não falha, ou devolve a falha para ser tratada.
7. **O contrato é para pessoas, a prova é para agentes.** O contrato precisa ser legível. A prova precisa ser conferida pelo verificador.
8. **Explícito é o que muda comportamento, custo ou contrato.** O resto pode ser inferido.

## Ideia

```zig
// O que significa contar linhas. Matemática, nunca executa.
spec lines(text: Seq<u8>) -> Nat =
    count(b in text where b == '\n')

// Não toca em nada e devolve exatamente o que a spec diz.
fn count_lines(text: &[u8]) -> usize
    effects { }
    ensures { result == lines(text) }

// Pode alocar em `mem`, e só nele. Se falhar, a lista fica como estava.
fn append(mem: Allocator, list: &mut List<u8>, x: u8) -> Result<void, OutOfMemory>
    effects { alloc(mem) }
    ensures {
        ok     => list.new == list.old ++ [x]
        failed => list.new == list.old
    }
```

O que não está em `effects` é proibido, inclusive panic e loop infinito.

O fluxo de trabalho imaginado:

1. Uma pessoa escreve ou revisa o contrato.
2. O compilador procura respostas absurdas que o contrato ainda aceita. Para "a saída está ordenada", ele avisa que `[]` serve para qualquer entrada.
3. Um agente escreve o código e a prova.
4. O verificador aceita ou rejeita.

## O que a prova não cobre

- **A intenção.** A prova garante o que o contrato diz, não o que a pessoa quis dizer.
- **A base confiável.** O verificador, o modelo da CPU, o sistema operacional e o hardware continuam sendo premissas.

## Questões em aberto

- Invariantes de loop ficam junto do código ou em um arquivo de provas?
- Como provar um limite para a pilha com ponteiros de função e FFI?
- Como combinar tipos dependentes, linearidade, empréstimos e efeitos sem perder a legibilidade?
- Como tratar concorrência?

## Inspirações

- [Rattle](https://github.com/anthropics/rattle): contratos e provas até o executável.
- [Verse](https://verselang.github.io/book/13_effects/): efeitos como parte do tipo.
- [Zig](https://ziglang.org): alocadores explícitos e nada de fluxo de controle escondido.
- [Rust](https://www.rust-lang.org): ownership e empréstimos.
- [Tracking Capabilities for Safer Agents](https://arxiv.org/abs/2603.00991): capabilities rastreadas nos tipos.
