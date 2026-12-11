O **Status** representa o estado atual e as capacidades mecânicas de um personagem. Ele é dividido nas seguintes categorias:

| Categoria                                                          | Status                                                                   |
| :----------------------------------------------------------------- | :----------------------------------------------------------------------- |
| **[[#Status de Saúde\|Saúde]]**                                    | Pontos de Vida (`PV`), Sanidade (`SAN`)                                  |
| **[[#Status Defensivos\|Defensivos]]**                             | Resistência a Danos (`RD`), Vontade (`VON`), Evasão (`EV`)               |
| **[[#Status de Progressão e Habilidades\|Progressão e Recursos]]** | Nível de Digestão (`ND`), Pontos de Espiritualidade (`PE`), Limiar de PE |
| **[[#Outros Status\|Outros]]**                                     | Deslocamento (`DESL`), Efeitos, Proficiências, Eminências, Habilidades   |

> [!info] Caminho e Sequência
> **Caminho** e **Sequência** também fazem parte do Status. Veja mais em [[Progressão]].

---

## Status de Saúde

### Pontos de Vida (`PV`)
Representam a vitalidade física do personagem. O cálculo inicial e por nível varia de acordo com o **Caminho**.
- **Menos da metade dos PV:** o personagem fica **[[#Outros Status|machucado]]**.
- **Dano único $\ge$ metade dos PV máximos:** o personagem fica **[[#Outros Status|debilitado]]**.
- **0 PV:** o personagem fica **[[#Outros Status|morrendo]]**.

### Sanidade (`SAN`)
Representa a saúde e estabilidade mental do personagem. O cálculo também varia conforme o **Caminho**.
- **Menos da metade da SAN:** o personagem fica **[[#Outros Status|pertubado]]**.
- **0 SAN:** o personagem fica **[[#Outros Status|perdendo o controle]]**.

---

## Status Defensivos

### Resistência a Danos (`RD`)
Resistência a ataques, sendo responsável por diminuir o dano recebido por um ataque. Podem ser específicas a certos tipos de dano ou gerais. Varia conforme **Eminências**, **Habilidades**, **Efeitos**, **Rituais**, etc.

### Vontade (`VON`)
Dificuldade (DT) necessária para que ataques ou efeitos mentais e/ou espirituais acertem o personagem.
- **Cálculo:** `5 + ESP + outros`

### Evasão (`EV`)
Dificuldade (DT) necessária para que ataques físicos acertem o personagem.
- **Cálculo:** `5 + DES + outros`

---

## Status de Progressão e Habilidades

### Nível de Digestão (`ND`)
Representa a porcentagem de digestão da poção da Sequência atual de um Beyonder, variando de **0%** a **100%**.
> Veja mais sobre **ND** em [[Progressão]].

### Pontos de Espiritualidade (`PE`)
Representam a reserva espiritual do personagem. Mecanicamente, são gastos para conjurar rituais, magias e ativar habilidades. O cálculo varia de acordo com o **Caminho**.

### Limiar de PE
Define a quantidade máxima de **PE** que um personagem pode gastar em um único turno, variando conforme sua **Sequência**:

| Sequência | Limiar de PE |
| :--- | :---: |
| **Não Beyonder** | `1` |
| **Sequência 9** | `2` |
| **Sequência 8** | `3` |
| **Sequência 7** | `5` |
| **Sequência 6** | `7` |
| **Sequência 5** | `9` |
| **Sequência 4** | `12` |
| **Sequência 3** | `15` |
| **Sequência 2** | `20` |
| **Sequência 1** | `25` |
| **Sequência 0** | `35` |
| **Acima da Sequência** | `∞` |

---

## Outros Status

- **Deslocamento (`DESL`):** capacidade de movimentação do personagem em combate.
  - **Cálculo:** `4 + DES + outros` quadrados *(cada quadrado equivale a **2m**)*.
- **Efeitos:** condições temporárias ou permanentes que afetam o personagem no momento (ex.: *machucado*, *morrendo*, *inconsciente*). Veja mais em [[Efeitos]].
- **Proficiências:** treinamentos e aptidões do personagem, desde o manejo de armas e armaduras até o domínio de idiomas.
- **Eminências:** características inerentes ao espírito e à existência do personagem, incluindo habilidades passivas, bônus, penalidades, afinidade espiritual e atenção divina. Veja mais em [[Eminências]].
- **Habilidades:** capacidades ativas do personagem, geralmente exigindo ativação manual e gasto de **PE**. Veja mais em [[Habilidades]].

#sistema #personagem #status