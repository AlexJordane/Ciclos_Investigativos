# Ciclos Investigativos — Cadeias Numéricas e Sistemas Dinâmicos Discretos

Aplicação educacional interativa desenvolvida em **Python/Streamlit** (com página inicial em **HTML** publicada no GitHub Pages) para a exploração de **cadeias numéricas**, **ciclos periódicos**, **bacias de atração** e **sistemas dinâmicos discretos**.

O projeto nasceu a partir da tarefa investigativa **Cadeias Numéricas e Ciclos** — na qual se aplica iterativamente uma regra condicional conforme a paridade de um número inteiro — e a generaliza em um laboratório visual interativo construído com **Streamlit**, **NetworkX** e **Matplotlib**.

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/Ciclos_Investigativos/
- **Aplicação Online (Streamlit):** https://ciclosinvestigativos.streamlit.app/
- **Repositório no GitHub:** https://github.com/AlexJordane/Ciclos_Investigativos/

---

## Tarefa Investigativa e Fundamento Matemático

### 1. A Tarefa Original (Cadeias Numéricas e Ciclos)

Escolhe-se um número inteiro inicial $n_0 \in \mathbb{Z}$ e aplica-se repetidamente a função $f: \mathbb{Z} \to \mathbb{Z}$ definida por:

$$f(n) = \begin{cases} \dfrac{n}{-2}, & \text{se } n \text{ é par} \\[8pt] n + 11, & \text{se } n \text{ é ímpar} \end{cases}$$

Por exemplo, partindo de $n_0 = -12$, obtém-se a cadeia:

$$-12 \to 6 \to -3 \to 8 \to -4 \to 2 \to -1 \to 10 \to -5 \to 6 \to \cdots$$

A sequência não retorna ao termo inicial $-12$, mas entra em um **ciclo periódico de comprimento $8$**.

### 2. Análise das Bacias de Atração em $\mathbb{Z}$

Para qualquer inteiro inicial $n$, quando $|n|$ é suficientemente grande, a aplicação da regra reduz estritamente a magnitude ao longo de no máximo dois passos (se $n$ é par, $|n/(-2)| = |n|/2$; se $n$ é ímpar, $n + 11$ é par e o passo seguinte resulta em $-(n+11)/2$). Logo, toda órbita permanece limitada e converge para um ciclo finito.

Além disso, observando a dinâmica módulo $11$:
- Somar $11$ preserva a classe de congruência: $n + 11 \equiv n \pmod{11}$.
- Dividir um número par por $-2$ equivale, módulo $11$, a multiplicar por $5$, pois $(-2) \cdot 5 = -10 \equiv 1 \pmod{11}$.

Como o subgrupo multiplicativo gerado por $5$ em $\mathbb{Z}_{11}^*$ é $\langle 5 \rangle = \{1, 3, 4, 5, 9\}$ (os resíduos quadráticos módulo $11$), o conjunto dos inteiros particiona-se em **exatamente três bacias de atração** disjuntas:

1. **Ciclo de comprimento $1$ (ponto fixo):** $[0]$ — atrai todos os múltiplos de $11$ ($n \equiv 0 \pmod{11}$).
2. **Ciclo de comprimento $8$:** $[-5, 6, -3, 8, -4, 2, -1, 10]$ — atrai todos os inteiros com $n \equiv 2, 6, 7, 8, 10 \pmod{11}$.
3. **Ciclo de comprimento $8$:** $[-7, 4, -2, 1, 12, -6, 3, 14]$ — atrai todos os inteiros com $n \equiv 1, 3, 4, 5, 9 \pmod{11}$.

### 3. Generalização no Laboratório

O aplicativo permite variar livremente o **divisor dos pares** ($2$ ou $-2$) e a **expressão para ímpares** em função de `x` (como `x + 11`, `x - 11`, `3*x + 1` — clássico problema de Collatz — ou `3*x - 1`), possibilitando investigar novas famílias de sistemas dinâmicos discretos.

---

## Arquivos e Ferramentas do Repositório

### 1. Página Inicial (`index.html`)
Portal de entrada publicado no GitHub Pages que apresenta a tarefa investigativa *Cadeias Numéricas e Ciclos* com seu diagrama ilustrativo e questões abertas (sem antecipar as conclusões), explica os modos do laboratório e direciona para a aplicação no Streamlit Cloud.

### 2. Aplicação Interativa em Streamlit (`Ciclos_st.py`)
Laboratório web interativo de sistemas dinâmicos discretos com dois modos de exploração na barra lateral:
- **Configuração das Regras:** seleção do divisor para pares (`2` ou `-2`) e campo para a expressão aplicada aos ímpares (padrão `x + 11`).
- **Modo 1 — Testar número único:** calcula e exibe o caminho percorrido em texto, detecta o ciclo/atrator (com proteção contra divergência para $|x| > 50\,000$) e renderiza o grafo direcionado destacando o valor inicial (azul), o percurso (cinza) e o ciclo final (laranja).
- **Modo 2 — Mapear faixa (intervalo):** analisa todos os inteiros de um intervalo `[mínimo, máximo]` (padrão `[-30, 30]`), lista todos os ciclos estáveis normalizados com seus respectivos comprimentos e plota o grafo completo das bacias de atração com cores distintas por ciclo.

**Como executar:**
```bash
streamlit run Ciclos_st.py
```

### 3. Dependências (`requirements.txt`)
Lista as bibliotecas Python necessárias para a execução local e no Streamlit Cloud: `streamlit`, `networkx` e `matplotlib`.

### Pré-requisito para execução local
Para rodar a aplicação Streamlit localmente, instale as dependências listadas em `requirements.txt`:
```bash
pip install -r requirements.txt
```

---

## Autoria

Elaborado por **Alex Jordane**, em colaboração com Inteligência Artificial (Gemini).
