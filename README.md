# 📖 Bíblia Almeida Corrigida Fiel em JSON

> **8** Não se aparte da tua boca o livro desta lei; antes medita nele dia e noite, para que tenhas cuidado de fazer conforme a tudo quanto nele está escrito; porque então farás prosperar o teu caminho, e serás bem-sucedido.
>
> **9** Não to mandei eu? Esforça-te, e tem bom ânimo; não temas, nem te espantes; porque o SENHOR teu Deus *é* contigo, por onde quer que andares.
>
> — **Josué 1:8-9** (ACF)

Os 66 livros da **Bíblia Almeida Corrigida Fiel (ACF)** em português, em arquivos JSON simples de usar em
aplicativos, sites e estudos.

**1.189 capítulos · 31.106 versículos**

📚 Procurando a outra tradução? Veja a **[Bíblia King James Fiel 1611 (BKJ 1611)](https://github.com/WilliamSampaio/pt-BR_BKJ1611)**, no mesmo formato.

🌍 Este repositório faz parte do **[Holy Dataset](https://github.com/WilliamSampaio/holy-dataset/blob/master/README.pt-BR.md)**, que reúne todas as traduções. Contribuições são bem-vindas!

## 🚀 Comece aqui

1. **[Baixe o arquivo pt-BR_ACF.zip](https://github.com/WilliamSampaio/pt-BR_ACF/raw/master/pt-BR_ACF.zip)**, com a Bíblia inteira.
2. Extraia. Os arquivos ficam na pasta `data/`.
3. Abra o capítulo que quiser: João 3, por exemplo, é `data/43_3.json`.

Para usar um só capítulo, nem precisa baixar tudo:

```
https://raw.githubusercontent.com/WilliamSampaio/pt-BR_ACF/master/data/43_3.json
```

## 🗂️ Como os arquivos funcionam

Cada capítulo é um arquivo chamado `LIVRO_CAPÍTULO.json`. O livro tem sempre dois dígitos, de `01`
(Gênesis) a `66` (Apocalipse).

| Arquivo | Conteúdo |
|---|---|
| `data/00.json` | Índice: nome e quantidade de capítulos de cada livro |
| `data/01_1.json` | Gênesis 1 |
| `data/19_23.json` | Salmos 23 |
| `data/66_22.json` | Apocalipse 22 |

Dentro de cada capítulo, `verses` traz os versículos em ordem:

```json
{
  "book": "João",
  "chapter": 3,
  "verses": ["<span style=\"TEXT-TRANSFORM: uppercase\">E havia </span>entre os fariseus um homem, chamado Nicodemos, príncipe dos judeus.", "..."]
}
```

A lista começa em zero, então o versículo 16 é `verses[15]`.

Os títulos dos Salmos, como "Salmo de Davi", não estão incluídos.

> [!NOTE]
> A ACF tem 4 versículos a mais que a [BKJ 1611](https://github.com/WilliamSampaio/pt-BR_BKJ1611), mas não é
> texto faltando: a divisão dos versículos é que muda no fim de Juízes 5, 1 Samuel 20 e 3 João, e em
> 1 Reis 22. Ao comparar as duas, atenção a 1 Reis 22: do versículo 45 da ACF em diante, o
> correspondente na BKJ tem um número a menos (o 45 da ACF é o 44 da BKJ).

<details>
<summary><strong>Ver o número de cada livro</strong></summary>

| Nº | Livro | Nº | Livro | Nº | Livro |
|---|---|---|---|---|---|
| 01 | Gênesis | 23 | Isaías | 45 | Romanos |
| 02 | Êxodo | 24 | Jeremias | 46 | I Coríntios |
| 03 | Levítico | 25 | Lamentações de Jeremias | 47 | II Coríntios |
| 04 | Números | 26 | Ezequiel | 48 | Gálatas |
| 05 | Deuteronômio | 27 | Daniel | 49 | Efésios |
| 06 | Josué | 28 | Oseias | 50 | Filipenses |
| 07 | Juízes | 29 | Joel | 51 | Colossenses |
| 08 | Rute | 30 | Amós | 52 | I Tessalonicenses |
| 09 | I Samuel | 31 | Obadias | 53 | II Tessalonicenses |
| 10 | II Samuel | 32 | Jonas | 54 | I Timóteo |
| 11 | I Reis | 33 | Miqueias | 55 | II Timóteo |
| 12 | II Reis | 34 | Naum | 56 | Tito |
| 13 | I Crônicas | 35 | Habacuque | 57 | Filemom |
| 14 | II Crônicas | 36 | Sofonias | 58 | Hebreus |
| 15 | Esdras | 37 | Ageu | 59 | Tiago |
| 16 | Neemias | 38 | Zacarias | 60 | I Pedro |
| 17 | Ester | 39 | Malaquias | 61 | II Pedro |
| 18 | Jó | 40 | Mateus | 62 | I João |
| 19 | Salmos | 41 | Marcos | 63 | II João |
| 20 | Provérbios | 42 | Lucas | 64 | III João |
| 21 | Eclesiastes | 43 | João | 65 | Judas |
| 22 | Cantares de Salomão | 44 | Atos | 66 | Apocalipse |

</details>

## 💻 Exemplos

Os dois mostram João 3:16.

**Python**, na pasta que contém `data/`:

```python
import json
import re

with open('data/43_3.json', encoding='utf-8') as arquivo:
    capitulo = json.load(arquivo)

versiculo = capitulo['verses'][15]
print(re.sub(r'<[^>]+>', '', versiculo))  # remove a formatação
```

**JavaScript**, direto da internet:

```js
const url =
  'https://raw.githubusercontent.com/WilliamSampaio/pt-BR_ACF/master/data/43_3.json';

fetch(url)
  .then((resposta) => resposta.json())
  .then(({ verses }) => console.log(verses[15].replace(/<[^>]+>/g, '')));
```

## ✨ Formatação do texto

Os versículos trazem tags `<span>` que preservam a formatação da edição. Alguns combinam dois estilos.

| Estilo na tag | Significado |
|---|---|
| `FONT-STYLE: italic` | Itálico: palavra acrescentada pelos tradutores |
| `FONT-VARIANT: small-caps` | Versalete, como em "Senhor" |
| `TEXT-TRANSFORM: uppercase` | Maiúsculas no início do capítulo |

Quer só o texto puro? Remova as tags, como nos exemplos acima.

## 🔎 Encontrou um erro?

[Abra uma issue](https://github.com/WilliamSampaio/pt-BR_ACF/issues) com a referência (por exemplo, "João 3:16"), como o texto está e como
deveria estar. Se puder, diga em qual edição você conferiu.

Para verificar os arquivos depois de uma alteração, use Python 3.12 ou mais recente, sem instalar mais nada:

```sh
python -m unittest
```

## ⚖️ Direitos autorais

Este é um projeto independente, sem vínculo com a editora. O texto da ACF pertence à **Sociedade
Bíblica Trinitariana do Brasil (SBTB)**, que exige autorização por escrito para usar mais de 1.100
versículos. Antes de publicar ou distribuir, consulte as [regras da SBTB](https://biblias.com.br/direitos-autorais).

O texto foi extraído de [biblias.com.br](https://biblias.com.br/acf-online) em 2024 e recebeu correções pontuais depois.
