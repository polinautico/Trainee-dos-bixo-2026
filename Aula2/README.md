# Aula 2 — Eletrônica Básica e Ferramentas

## Por que você precisa disso?

Antes de programar qualquer coisa no barco, você precisa entender o que está acontecendo fisicamente nos fios. Um código perfeito não salva um circuito com resistor errado — o LED queima, o Arduino para de funcionar, ou pior, a bateria vai a zero sem aviso.

Essa aula é o vocabulário mínimo para você parar de queimar componente por ignorância.

---

## 1. Grandezas Fundamentais

Tudo em eletrônica gira em torno de quatro grandezas:

| Grandeza | Símbolo | Unidade | Analogia com água |
|----------|---------|---------|-------------------|
| **Tensão** | V | Volt (V) | Pressão na cano |
| **Corrente** | I | Ampere (A) | Vazão (litros/segundo) |
| **Resistência** | R | Ohm (Ω) | Diâmetro do cano (quanto dificulta o fluxo) |
| **Potência** | P | Watt (W) | Energia por segundo |

A analogia com água não é perfeita, mas ajuda a intuir: tensão "empurra" a corrente pelo circuito, e a resistência dificulta esse fluxo.

---

## 2. Lei de Ohm

A relação entre as três grandezas principais:

```
V = R × I
```

Ou rearranjando:

```
I = V / R          R = V / I
```

**Triângulo de memorização:**

```
      ┌───┐
      │ V │
      └─┬─┘
    ┌───┴───┐
    │ R │ I │
    └───────┘
```

Cubra a grandeza que quer calcular — as duas que sobram indicam a operação (lado a lado = multiplicar, uma sobre a outra = dividir).

### Exemplo prático

Um LED tem tensão de operação de 2V e precisa de 20mA (0,02A) de corrente. A alimentação é 5V. Qual resistor usar?

```
Tensão no resistor = 5V - 2V = 3V   (o que "sobra" para o resistor)
R = V / I = 3 / 0,02 = 150Ω
```

Arredonde para o valor comercial mais próximo: **150Ω** (existe comercialmente) ou **220Ω** (mais seguro, corrente um pouco menor).

---

## 3. Circuitos em Série e Paralelo

### Série — componentes no mesmo caminho

```
5V ──[ R1 ]──[ R2 ]──[ LED ]── GND
```

- A **corrente é igual** em todos os componentes
- A **tensão se divide** entre eles
- Se um componente falhar (abrir), o circuito inteiro para

### Paralelo — componentes em caminhos alternativos

```
        ┌──[ LED 1 ]──┐
5V ─────┤             ├─── GND
        └──[ LED 2 ]──┘
```

- A **tensão é igual** em todos os ramos
- A **corrente se divide** entre os ramos
- Se um componente falhar, os outros continuam funcionando

> No barco: os sistemas de bordo (sensores, luzes, Arduino) ficam em paralelo na alimentação — um falhar não derruba os outros.

---

## 4. Protoboard

A protoboard (ou breadboard) é uma placa com furos conectados internamente — permite montar circuitos sem solda.

```
    a b c d e   f g h i j
1  [· · · · ·] [· · · · ·]
2  [· · · · ·] [· · · · ·]
3  [· · · · ·] [· · · · ·]
   ═══════════════════════   ← barramento + (vermelho)
   ═══════════════════════   ← barramento - (azul/preto)
```

**Regras internas de conexão:**

- Cada **linha numerada** (1, 2, 3...) conecta os 5 furos do lado A–E entre si, e os 5 furos do lado F–J entre si. Os dois grupos **não se conectam** — a divisão no meio é isolada.
- Os **barramentos laterais** (linhas vermelha e azul) são conectados ao longo de toda a extensão — use para distribuir VCC (5V) e GND.
- Componentes em **colunas diferentes** na mesma linha **estão conectados**.

![Protoboard interna](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Breadboard_scheme.svg/800px-Breadboard_scheme.svg.png)

**Erros comuns:**
- Ligar dois pinos do mesmo componente (ex: duas pernas de um resistor) na mesma linha — o componente fica em curto-circuito com ele mesmo
- Cruzar a divisão central achando que está conectado
- Esquecer de ligar o barramento GND no GND do Arduino

---

## 5. Resistores

Resistores limitam a corrente no circuito. São identificados por um **código de cores** impresso em anéis:

![Código de cores resistor](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e3/Resistor_color_codes.png/800px-Resistor_color_codes.png)

| Cor | Dígito | Multiplicador |
|-----|--------|---------------|
| Preto | 0 | ×1 |
| Marrom | 1 | ×10 |
| Vermelho | 2 | ×100 |
| Laranja | 3 | ×1.000 |
| Amarelo | 4 | ×10.000 |
| Verde | 5 | ×100.000 |
| Azul | 6 | ×1.000.000 |
| Violeta | 7 | — |
| Cinza | 8 | — |
| Branco | 9 | — |
| Dourado | — | ×0,1 (tolerância 5%) |
| Prata | — | ×0,01 (tolerância 10%) |

**Resistor de 4 anéis:** 1º dígito, 2º dígito, multiplicador, tolerância.

Exemplo: Marrom–Preto–Vermelho–Dourado = 1, 0, ×100, ±5% = **1000Ω = 1kΩ**

**Valores comerciais comuns que você vai usar:** 100Ω, 150Ω, 220Ω, 330Ω, 470Ω, 1kΩ, 4,7kΩ, 10kΩ

---

## 6. LEDs

LED (Light Emitting Diode) é um diodo que emite luz. Diodos só deixam corrente passar em **um sentido** — polaridade importa.

```
        Anodo (+)    Catodo (-)
              │           │
    ──────────┤>|──────────
              │           │
           perna         perna
           maior         menor
           (longa)       (curta)
```

![LED perna longa e curta](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/LED%2C_5mm%2C_green_%28en%29.svg/400px-LED%2C_5mm%2C_green_%28en%29.svg.png)

**Identificando os terminais:**
- Perna **longa** = anodo = positivo → conecta ao VCC (via resistor)
- Perna **curta** = catodo = negativo → conecta ao GND
- Dentro do encapsulamento: a "bigorna" (parte maior de metal) é o catodo

**Tensões típicas de operação:**

| Cor | Tensão (Vf) |
|-----|-------------|
| Vermelho | ~2,0V |
| Amarelo | ~2,1V |
| Verde | ~2,2V |
| Azul / Branco | ~3,2V |

**Nunca ligue um LED direto no Arduino sem resistor** — a corrente vai destruir o LED e pode danificar o pino do Arduino.

---

## 7. Multímetro

O multímetro é o instrumento mais importante do bancada. Com ele você mede tensão, corrente, resistência e verifica continuidade.

```
       ┌─────────────────┐
       │    DISPLAY      │
       │                 │
       │  ┌───────────┐  │
       │  │  seletor  │  │
       │  └───────────┘  │
       │                 │
       │  COM  VΩmA  10A │
       └──│────│────│────┘
          │    │    └── correntes altas (>200mA)
          │    └─────── tensão, resistência, correntes baixas
          └──────────── referência (sempre aqui)
```

### Medir tensão DC (V⎓)

1. Seletor em **V⎓** (tensão contínua) — selecione uma escala acima do valor esperado
2. Ponta **vermelha** no ponto de maior potencial
3. Ponta **preta** no GND (referência)
4. Leia o valor — se aparecer negativo, inverta as pontas

### Medir resistência (Ω)

1. **Componente fora do circuito** — nunca meça resistência com o circuito energizado
2. Seletor em **Ω** na escala adequada
3. Pontas nas duas extremidades do resistor
4. Leia o valor

### Testar continuidade (🔊)

1. Seletor no símbolo de buzzer/diodo
2. Toque as pontas nos dois pontos que quer verificar se estão conectados
3. Bipa = continuidade (conectados)
4. Silêncio = circuito aberto (não conectados)

> Use continuidade para verificar trilhas da protoboard, cabos e conexões antes de energizar o circuito.

### Medir corrente (A)

> ⚠️ Medir corrente exige colocar o multímetro **em série** no circuito — você precisa abrir o circuito e inserir o multímetro no caminho da corrente. Errar aqui pode queimar o fusível interno do multímetro.

1. Ponta vermelha na entrada **mA** (correntes baixas) ou **10A**
2. Abra o circuito no ponto de medição
3. Insira o multímetro em série
4. Energize e leia

---

## 8. GND — a referência do circuito

GND (ground, terra) não é necessariamente "zero volts absoluto" — é o **ponto de referência** do seu circuito. Todas as tensões são medidas em relação a ele.

**Regra crítica:** todos os componentes que trabalham juntos precisam **compartilhar o mesmo GND**. Se você alimenta um módulo externo com uma fonte diferente do Arduino, ligue os GNDs das duas fontes — caso contrário, os sinais não fazem sentido.

```
Arduino GND ──────────────────── GND módulo externo
                    │
                 GND comum
```

---

## 9. Calculando o Resistor do LED (passo a passo)

Você vai precisar disso hoje e em todas as aulas com LED.

**Dados:**
- Alimentação: 5V (saída do Arduino)
- Tensão do LED (Vf): olhe a tabela acima pela cor
- Corrente desejada: 10–20mA (0,010–0,020A) — mantenha nessa faixa

**Cálculo:**

```
1. Tensão no resistor = Vcc - Vf
   Ex: 5V - 2V = 3V

2. R = V_resistor / I_desejada
   Ex: 3V / 0,015A = 200Ω

3. Escolha o valor comercial mais próximo acima
   Ex: 220Ω ✓
```

**Verificação (opcional mas recomendada):**
```
I_real = V_resistor / R_escolhido
Ex: 3V / 220Ω = 0,0136A = 13,6mA  ← dentro da faixa, ok
```

---

## Prática

### Exercício 1 — LED simples

**Objetivo:** montar o circuito mais básico e verificar que os cálculos batem com a realidade.

1. Escolha um LED vermelho (Vf ≈ 2V)
2. Calcule o resistor para 15mA com alimentação 5V
3. Monte na protoboard: `5V → resistor → LED → GND`
4. Conecte o 5V e GND ao Arduino (pinos de alimentação, sem código)
5. Verifique que o LED acende
6. Meça com o multímetro:
   - Tensão nos terminais do LED (deve ser ≈ Vf)
   - Tensão nos terminais do resistor (deve ser ≈ 5V - Vf)
   - Confirme que Vled + Vresistor ≈ 5V

### Exercício 2 — Divisor de tensão

O divisor de tensão é o circuito mais comum em sensores analógicos. Você vai usá-lo nas próximas aulas para ler a bateria do barco.

```
5V
 │
[R1]
 │
 ├──── Vout = 5V × R2 / (R1 + R2)
 │
[R2]
 │
GND
```

1. Use R1 = 10kΩ e R2 = 10kΩ
2. Monte na protoboard
3. Calcule Vout esperado: `5 × 10k / (10k + 10k) = 2,5V`
4. Meça Vout com o multímetro — deve bater com o cálculo
5. Troque R2 por 4,7kΩ e calcule/meça novamente

> Pergunta: se quisermos ler uma bateria de 12V com o Arduino (que só aceita até 5V), que valores de R1 e R2 usaríamos para que 12V → 5V na saída do divisor?

### Desafio — Semáforo passivo

Sem usar Arduino. Apenas resistores, LEDs e a alimentação de 5V:

1. Monte três LEDs (vermelho, amarelo, verde) em paralelo na alimentação
2. Calcule resistores individuais para cada cor (Vf diferente)
3. Todos devem acender com brilho similar (mesma corrente)
4. Meça a tensão e corrente em cada ramo

---

## Missão da Aula 2

1. Fazer os Exercícios 1 e 2
2. Criar pasta `Aula2/seu-nome/`
3. Copiar `Aula2/template-relatorio.md` para `Aula2/seu-nome/relatorio.md`
4. Preencher o relatório com: cálculos, foto do circuito montado, foto das medições no multímetro
5. `git add Aula2/seu-nome/relatorio.md`
6. `git commit -m "[Aula 2] Relatório - Seu Nome"`
7. `git push origin seu-nome`
8. Abrir PR com título `[Aula 2] Eletrônica Básica - Seu Nome`

**Entregável:** PR com relatório mostrando cálculos + evidência das medições reais.
