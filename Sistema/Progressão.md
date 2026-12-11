Ao se tornar um **Beyonder**, o indivíduo precisa digerir a poção de sua Sequência atual e consumir as poções das próximas Sequências para ascender.

---

## Digestão e Nível de Digestão (`ND`)

Cada Sequência de um Caminho carrega um significado e um simbolismo próprios — o chamado **Método de Atuação**. Desse simbolismo derivam as **perícias associadas** àquela Sequência.

O **Nível de Digestão (`ND`)** representa a porcentagem da poção atual que já foi assimilada pelo Beyonder (de `0%` a `100%`). Os ganhos de `ND` são coordenados pelo Mestre e obtidos por meio de:
- **Testes de perícia:** sucessos em testes das perícias associadas à Sequência atual.
- **Interpretação e narrativa:** ações alinhadas ao simbolismo da Sequência, interações com personagens e eventos narrativos.

> [!warning] Trava de Digestão (Sequência 5 em diante)
> Ao tentar avançar para a **Sequência 5 ou superior**, o Beyonder fica travado em **`99%` de ND** até concluir o **Ritual de Progressão** da Sequência desejada, momento em que atinge **`100%`**.

---

## Como Progredir de Sequência

Para avançar para a próxima Sequência, o Beyonder deve cumprir as seguintes etapas:
1. **Conhecimento:** descobrir o **nome** (idêntico ao da Sequência) e a **receita** da poção.
2. **Preparo:** produzir a poção ou contratar alguém capaz de prepará-la.
3. **Consumo:** ingerir a poção e realizar o **Teste de Progressão**.

> [!info] Conhecimento no Mundo (Metagame)
> Embora os nomes das Sequências estejam listados no livro de regras, os personagens **não os conhecem automaticamente**. Um membro dos *Nighthawks*, por exemplo, terá fácil acesso às informações do caminho do *Sem Sono*, mas saberá muito pouco sobre os caminhos do *Espectador* ou do *Espreitador de Mistérios*.
>
> As **receitas das poções** são criadas pelo Mestre com base no simbolismo e nos ingredientes ligados a cada Sequência.

---

## Teste de Progressão

Ao beber a poção, o jogador realiza um **Teste de Progressão** (que não utiliza nenhuma perícia):

`1d20 + Bônus de Ritual/Ambiente`

### Dificuldade do Teste (`DT`)
A dificuldade base para estabilizar a poção depende da Sequência alvo (`S`):

`DT = 10 + (9 - S)`

| Sequência Alvo (`S`) | Cálculo | Dificuldade (`DT`) |
| :---: | :---: | :---: |
| **Sequência 9** | `10 + 0` | `10` |
| **Sequência 8** | `10 + 1` | `11` |
| **Sequência 7** | `10 + 2` | `12` |
| **Sequência 6** | `10 + 3` | `13` |
| **Sequência 5** | `10 + 4` | `14` |
| **Sequência 4** | `10 + 5` | `15` |
| **Sequência 3** | `10 + 6` | `16` |
| **Sequência 2** | `10 + 7` | `17` |
| **Sequência 1** | `10 + 8` | `18` |
| **Sequência 0** | `10 + 9` | `19` |

### Bônus de Ambiente e Rituais
O bônus aplicado à rolagem é definido pelo Mestre conforme a preparação feita pelo jogador:
- **Sequências 9 a 6 (Opcional):** preparar um ambiente propício ou realizar um pequeno ritual alinhado ao simbolismo da nova Sequência concede um **bônus pequeno**, que cresce conforme a magnitude, o significado e a dificuldade do preparo.
- **Sequência 5 em diante (Obrigatório):** os jogadores devem planejar e executar **Rituais de Progressão** massivos e significativos baseados no simbolismo da Sequência alvo. Além de serem pré-requisito para a progressão (destravando os `100%` de `ND`), esses rituais concedem **bônus muito superiores** aos das Sequências baixas, julgados pelo Mestre conforme seu impacto, simbolismo e dificuldade.

>[!note] Exemplos de Rituais de Progressão
> Na seção de determinada sequência, quando aplicável, é possível encontrar um exemplo de um **Ritual de Progressão** válido, juntamente com a sugestão de bônus para o teste.

---

## Falha na Progressão

Falhar no Teste de Progressão funciona de maneira diferente dos testes comuns: **o Beyonder ainda avança de Sequência**, mas sofre danos permanentes à sua estabilidade mental.

Ao falhar, a **Sanidade (`SAN`) máxima** do personagem é reduzida permanentemente de acordo com a fórmula:

`Perda de SAN Máxima = (DT - Resultado do Teste) + PD`

### Penalidade por Digestão (`PD`)
Beber uma poção sem digerir completamente a anterior agrava drasticamente a perda de Sanidade. Consulte a tabela abaixo para encontrar a **`PD`**:

| Nível de Digestão (`ND`) | Penalidade (`PD`) |
| :---: | :---: |
| `100%` | `0` |
| `90% – 99%` | `+5` |
| `80% – 89%` | `+10` |
| `70% – 79%` | `+15` |
| `60% – 69%` | `+20` |
| `50% – 59%` | `+25` |
| `40% – 49%` | `+30` |
| `30% – 39%` | `+35` |
| `20% – 29%` | `+40` |
| `10% – 19%` | `+45` |
| `0% – 9%` | `+50` |

> [!example] Exemplo de Falha
> Um Beyonder de Sequência 8 com **`85%` de ND** (`PD = +10`) bebe a poção de **Sequência 7** (`DT = 12`). Ele tira **`9`** no teste total e falha.
> - **Cálculo:** `(12 - 9) + 10 = 13`
> - **Resultado:** Ele se torna um Sequência 7, mas sua **SAN máxima** diminui permanentemente em **`13` pontos**.

---
#sistema #personagem #progressão #beyonder
