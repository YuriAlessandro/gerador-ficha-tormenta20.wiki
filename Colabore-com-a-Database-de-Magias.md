Uma das partes mais trabalhosas do projeto é transcrever os textos para o código. Com o projeto da [Database](https://yurialessandro.github.io/gerador-ficha-tormenta20/#/database/ra%C3%A7as) isso ficou ainda mais complicado, pois precisamos completar as magias com todos os **aprimoramentos**.

Se você está interessado em ajudar a transcrever os aprimoramentos de magias para o projeto, acesse a seguinte planilha:

https://docs.google.com/spreadsheets/d/1xs_umwSjgyr1WA6_Ur7Ia3-YwMTH2gQda0WWtGB0khA/edit?usp=sharing

# Como transcrever do livro para a planilha

Todas as melhorias devem seguir o seguinte formato:

```
{
  addPm: <PM>,
  text: '<TEXTO>',
},
{
  addPm: <PM>,
  text: '<TEXTO>',
},																					
```

# Exemplo

Vamos utilizar como exemplo a magia **Comunhão com a Natureza**, divina de terceiro círculo. No livro, ela possui os seguintes aprimoramentos:

![image](https://user-images.githubusercontent.com/14967048/181844663-469e3c9e-fce9-4511-920a-120b96279171.png)

Isso significa que devemos criar a seguinte estrutura na planilha (e no código):

```
{
  addPm: 3,
  text: 'aumenta o número de dados de auxílio em +2',
},
{
  addPm: 4,
  text: 'muda o tipo dos dados de auxílio para d6.',
},
{
  addPm: 8,
  text: 'muda o tipo dos dados de auxílio para d8.',
},																					
```
