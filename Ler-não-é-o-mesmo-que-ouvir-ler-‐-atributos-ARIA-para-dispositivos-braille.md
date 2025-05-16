Haverá algum axioma que conduz os 4 princípios de acessibilidade: Percetível, Operável, Compreensível e Robusto?

Eu arriscaria que sim. 1 conteúdo que se Transforma Harmoniosamente para ir ao encontro da diversidade Humana.

Aqui fica um atributo ARIA (*) só para utilizadores de linhas braille - "Porque ler não é o mesmo que ouvir ler".

```html
<button aria-braillelabel="****">
  <img alt="4 estrelas" src="images/4stars.jpg">
</button>
```

1 conteúdo, 3 formas de acesso, 3 resultados personalizados:

- Visualmente vamos ver uma imagem com 4 estrelas.
- Usando leitor de ecrã com sintetizador de fala vamos ouvir ler "4 estrelas".
- usando leitor de ecrã e linha braille vamos tatear 4 asteriscos.

---
(*) - o atributo `aria-braillelabel` é exploratório e ainda não faz parte de nenhuma versão formal das especificações ARIA. Se não continuarmos a perder leitores de braille ao ritmo atual (apenas 10% das pessoas cegas lêem braille fluentemente) talvez este tipo de elementos ao serviço da representação em braille possam surgir em futuras versões da especificação.