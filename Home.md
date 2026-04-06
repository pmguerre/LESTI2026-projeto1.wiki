# A sintaxe básica do Markdown

[Link para página extendida](Sintaxe-Extendida)

Acima está um exemplo do um cabeçalho de nível 1.
Não esquecer o espaço depois do sinal #

Esta linha está separada com uma linha em branco, o que quer dizer que é um novo parágrafo.

## Listas

Listas podem ser _bullet list_ ou listas ordenadas

### Listas ordenadas

1. primeiro elemento
2. inseri este aqui
2. segundo elemento
3. terceiro elemento

outro exemplo:

7. item 7
8. item 7
9. item 7
   1. ola
10. item 8
    1. sdf
       - item

### Listas não ordenadas (_bullet_)

- item 1
- item 2
  - sub 1
  - sub 2
    - sub sub 1
- item 3
- item 4

## Realces

- _itálico_, escrevendo o texto entre dois _
- **Negrito**, escrevendo o texto entre dois sinais **
- **_Negrito itálico_**
- por vezes aparece texto ~~riscado~~, isso é feito escrevendo entre dois sinais ~~
- ``Fonte de espaçamento fixo`` entres dois sinais ``

## Links

Links são criado usando parenteses retos imediatamente seguidos de parenteses curvos ``[]()``

Vamos exemplificar com uma lista de alguns links:

- [Universidade do Algarve](https://www.ualg.pt)
- [Github](https://github.com)

Outra forma de criar links:

- [Google][Google search]
- [Markdown Guide]
- [Tutoria da Ualg][1]

## Imagens

Para inserir imagens é o link, com o ! antes

![](https://seekicon.com/free-icon-download/markdown_4.png)


## código

o código pode ser aparecer na mesma linha usando `print("hello")`, o codigo esta no "meio" do texto

para "blocos" de código, vamos usar ```

```python
n = int(input("um numero: "))

y = 2* n

print(f"y = {y}")
```

## Citações

para citar algo/alguem usa-se >

> Ser ou não ser,
> eis a questão

---

[Voltar às parte das listas](#listas)

[Google search]: https://google.com
[1]: https://tutoria.ualg.pt
[Markdown Guide]: https://www.markdownguide.org
