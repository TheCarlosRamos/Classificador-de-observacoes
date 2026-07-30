

## 1. Visão Geral

Este projeto é um **classificador inteligente de anotações pedagógicas**. Ele lê uma planilha com observações textuais sobre alunos (ex.: "Thiago conversou muito hoje", "Ana entregou o trabalho em dia") e, automaticamente:

- Identifica a **área principal** do comportamento (ex.: Disciplina, Desempenho, Emoção);
- Extrai **subcategorias específicas** contidas no texto (ex.: "Indisciplina", "Progresso acadêmico", "Sinais de ansiedade");
- Atribui um **Score de tendência** numérico (de -2 a +2) para medir a evolução do aluno ao longo do tempo;
- Gera **relatórios visuais** (gráficos) para facilitar a análise pedagógica e a tomada de decisão.

---

## 2. Formato de Entrada (Planilha)

O sistema espera uma planilha Excel (`.xlsx`) com, **no mínimo**, as seguintes colunas:

| Coluna       | Descrição                                                                 |
| :----------- | :------------------------------------------------------------------------ |
| **Aluno**    | Nome completo do estudante.                                               |
| **Data**     | Data da observação (formato `DD/MM/AAAA`).                                |
| **Anotação** | Texto descritivo sobre o comportamento, desempenho ou ocorrência do dia. |

> **Importante:** Colunas extras (ex.: `Matrícula`) são preservadas no arquivo de saída, mas não são usadas no processo de classificação.

---

## 3. Como a Classificação Funciona (Taxonomia Hierárquica)

Diferente de um classificador simples que joga todas as possibilidades de uma vez, este sistema usa uma **estratégia em duas etapas** para ser mais preciso:

### Etapa 1 – Categoria Principal
O modelo escolhe **apenas uma** das 8 grandes áreas que melhor representa o texto. São elas:

1. Desempenho acadêmico
2. Comportamento e disciplina
3. Participação e engajamento
4. Frequência e pontualidade
5. Bem-estar emocional e saúde
6. Contexto familiar e social
7. Encaminhamentos e comunicação institucional
8. Reconhecimento e elogio

###  Etapa 2 – Subcategorias (Multi‑rótulo)
Dentro da área escolhida, o modelo avalia **todas as subcategorias** daquela área (existem 34 no total). Ele mantém **todas** as subcategorias que obtiverem uma confiança superior a **40%** (limiar ajustável).  
Isso permite que uma única anotação receba múltiplos rótulos, como:
- *"Comportamento desrespeitoso"* **e** *"Conflito com colegas"* ao mesmo tempo.

---

## 4. O que significam as colunas geradas no arquivo de saída?

Após rodar o notebook, o arquivo `observacoes_classificadas.xlsx` terá estas novas colunas:

| Coluna nova                  | O que significa?                                                                                                   |
| :--------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **Categoria_Principal**      | A grande área escolhida pelo modelo (ex.: "Comportamento e disciplina").                                           |
| **Confianca_Categoria**      | Quão confiante o modelo está na escolha da categoria principal (0 a 1). Valores acima de 0.7 são geralmente bons.  |
| **Subcategorias**            | Lista de rótulos específicos identificados no texto (separados por `;`). Ex.: "Indisciplina; Conflito com colegas". |
| **Confianca_Subcategorias**  | Nível de confiança para cada subcategoria listada.                                                                 |
| **Score**                    | **Média aritmética** dos pesos numéricos das subcategorias. Serve como um "termômetro" do aluno.                  |

---

## 5. Interpretando o Score (Tendência do Aluno)

O **Score** é calculado automaticamente com base nas subcategorias. Cada subcategoria tem um peso que varia de **-2 (muito negativo)** a **+2 (muito positivo)**.

| Faixa de Score | Interpretação Pedagógica                                                         |
| :------------- | :------------------------------------------------------------------------------- |
| **+1,5 a +2**  | Observações extremamente positivas (elogios, excelente desempenho, liderança).   |
| **+0,5 a +1,4**| Tendência boa – aluno engajado, cumprindo regras e com bom rendimento.           |
| **-0,4 a +0,4**| Neutro – observações mistas (ex.: problemas de saúde + bom comportamento) ou apenas registros factuais. |
| **-0,5 a -1,4**| Tendência de alerta – indícios de indisciplina, queda de rendimento ou desinteresse. |
| **-1,5 a -2**  | Crítico – agressividade, evasão escolar, plágio ou medidas disciplinares graves. |

###  Atenção especial para categorias com score `0`:
Subcategorias relacionadas à **saúde**, **questões emocionais** e **contexto familiar** possuem peso **zero** propositalmente. Elas **não são boas nem ruins** – são **sinalizadores** de que o aluno pode precisar de apoio da psicologia ou assistência social. Se o gráfico de tendência mostrar uma linha plana no zero, verifique as subcategorias: pode indicar que as anotações estão focadas apenas nesses aspectos contextuais.

---

## 6. Guia para Interpretar os Gráficos Gerados

O notebook gera 5 tipos de visualizações. Veja o que cada uma revela:

###  1. Distribuição de Categorias Principais (Barras Empilhadas)
- **O que mostra:** A quantidade de observações de cada categoria principal para cada aluno.
- **Como interpretar:**  
  - Se um aluno tem muitas barras vermelhas/laranjas (ex.: "Comportamento e disciplina" ou "Desempenho insuficiente"), ele pode estar enfrentando dificuldades estruturais.  
  - Muitas barras azuis/verdes ("Reconhecimento" ou "Participação") indicam um perfil positivo.

###  2. Subcategorias mais Frequentes (Barras Horizontais)
- **O que mostra:** As 5 subcategorias que mais aparecem nas anotações de cada aluno.
- **Como interpretar:**  
  - Se "Falta de interesse ou apatia" aparece com alta frequência para um aluno que antes tinha "Participação ativa", isso é um sinal de regressão.  
  - Ajuda a identificar o *motivo exato* por trás da categoria principal.

###  3. Evolução Temporal do Score (Linha do Tempo)
- **O que mostra:** A variação do Score ao longo das datas para cada aluno.
- **Como interpretar (o gráfico mais importante):**  
  - **Linha subindo**: O aluno está melhorando (mais elogios, menos ocorrências).  
  - **Linha descendo**: O aluno está piorando (atenção redobrada necessária).  
  - **Linha reta no zero**: As observações são majoritariamente neutras (ex.: faltas justificadas, questões de saúde, reuniões de rotina).  
  - **Picos repentinos**: Verifique a anotação daquela data – pode ter sido um evento muito positivo ou muito negativo.

###  4. Evolução das Categorias Principais (Área Empilhada)
- **O que mostra:** Como a *natureza* das observações muda ao longo do tempo (ex.: de "Disciplina" para "Reconhecimento").
- **Como interpretar:**  
  - Se a área de "Comportamento negativo" diminui enquanto a de "Reconhecimento" cresce, o plano de intervenção está funcionando.  
  - Se uma categoria "saúde" começa a aparecer do nada, pode indicar um problema extraclasse que está afetando o aluno.

### 5. Diagrama Sunburst (Interativo – Plotly)
- **O que mostra:** Uma visão hierárquica completa (Categoria Principal → Subcategorias) para um aluno específico, onde o tamanho dos blocos representa a frequência.
- **Como interpretar:**  
  - Passe o mouse para ver os números exatos.  
  - Identifique rapidamente quais subcategorias dominam o perfil do aluno de forma visual e intuitiva.

---

## 7. Dicas para Utilização Pedagógica

1. **Identificação precoce**: Alunos com Score consistentemente abaixo de -0.5 merecem um plano de ação individualizado.
2. **Validação humana**: O modelo tem cerca de 80-90% de acerto, mas **sempre revise** as classificações com confiança baixa (abaixo de 0.6) para evitar falsos positivos.
3. **Ajuste do limiar**: Se você achar que o modelo está colocando subcategorias demais, aumente o valor de `THRESHOLD_SUBCATEGORIA` na célula de classificação (ex.: de 0.40 para 0.60). Se estiver colocando de menos, diminua (ex.: 0.25).
4. **Contexto é rei**: O Score não substitui o olhar do professor. Use os gráficos para *direcionar* a atenção, não para *substituir* o julgamento profissional.

---

## 8. Requisitos Técnicos

- **Plataforma:** Kaggle (recomendado) ou ambiente local com Python 3.10+.
- **GPU:** Recomendada para acelerar o processamento do modelo (ativo no Kaggle em `Settings > Accelerator`).
- **Bibliotecas principais:** `pandas`, `transformers`, `torch`, `plotly`, `tqdm`.

---

> **Conclusão:** Este sistema transforma anotações textuais soltas em **dados estruturados e temporais**, permitindo que coordenadores e professores enxerguem padrões de comportamento e desempenho que seriam invisíveis a olho nu. Use-o como uma ferramenta de apoio à gestão escolar baseada em evidências. 
