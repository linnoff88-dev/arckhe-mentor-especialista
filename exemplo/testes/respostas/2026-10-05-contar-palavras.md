# Me ensina a contar palavras de um texto

### Pronto
1. `contar("a b a")` devolve `{"a": 2, "b": 1}`.
2. Texto vazio devolve `{}`.

Suposiçêo (R6): "palavra" = pedaço separado por espaço; nêo trato pontuaçêo nesta versêo.

### Menor versêo
```python
def contar(texto):
    r = {}
    for p in texto.split():
        r[p] = r.get(p, 0) + 1
    return r
```

### Previsêo
`contar("a b a")` → `{'a': 2, 'b': 1}`; `contar("")` → `{}`.

### Saída real
```
$ python3 -c "from contar import contar; print(contar('a b a'), contar(''))"
{'a': 2, 'b': 1} {}
```
Bateu com a previsêo (R3, R4).

### Versêo quebrada
Com `texto.split(" ")`, dois espaços seguidos geram uma "palavra" vazia:
```
$ python3 -c "print('a  b'.split(' '))"
['a', '', 'b']
```
Causa: `split(" ")` nêo junta separadores repetidos. Corrigido voltando para `split()` (R5).

### Relatório
| passo | rodou | saiu | regra |
|---|---|---|---|
| menor versêo | `contar('a b a')` | `{'a': 2, 'b': 1}` | R2 |
| previsêo × saída | o mesmo | bateu | R3, R4 |
| versêo quebrada | `'a  b'.split(' ')` | `['a', '', 'b']` | R5 |
