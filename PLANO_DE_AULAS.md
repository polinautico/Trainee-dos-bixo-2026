# Plano de Aulas — Trainee Elétrica & Embarcados 2026
## Poli Náutico

> **Público:** Ingressantes sem experiência prévia em eletrônica ou programação embarcada.
> **Objetivo final:** Cada trainee implementa e documenta um subsistema real do barco.

---

## Visão Geral

| # | Tema | Duração |
|---|------|---------|
| 1 | Git e GitHub | 2h |
| 2 | Eletrônica Básica e Ferramentas | 2h |
| 3 | Microcontroladores e Arduino | 2h |
| 4 | Saídas Digitais, PWM e Atuadores | 2h |
| 5 | Entradas Analógicas e Sensores de Bordo | 2h |
| 6 | Comunicação Serial e I2C | 2h |
| 7 | Rádio Controle e Telemetria | 2h |
| 8 | Esquemáticos e PCB com KiCad | 2h |
| 9 | Projeto Final — Integração do Sistema do Barco | 3h |

---

## Aula 1 — Git e GitHub

### Objetivos
- Entender por que controle de versão é obrigatório em projetos de equipe
- Configurar Git local e conta no GitHub
- Executar o fluxo completo: clone → branch → commit → push → PR

### Conteúdo
1. Problema sem controle de versão (conflito de arquivos, "qual versão é a final?")
2. Conceitos: repositório, commit, branch, merge, PR
3. Instalação e configuração (`git config --global user.name` / `user.email`)
4. Clone do repositório da equipe
5. Criando e alternando branches (`git checkout -b seu-nome`)
6. Ciclo: `git add` → `git commit -m "mensagem descritiva"` → `git push`
7. Abrindo um Pull Request no GitHub
8. Boas práticas: mensagens de commit descritivas, uma feature por branch, nunca commitar direto na main

### Prática
1. Clonar o repositório `Trainee-dos-bixo-2026`
2. Criar branch com o próprio nome (`git checkout -b seu-nome`)
3. Criar arquivo `seu-nome/apresentacao.md` com: nome, curso, por que entrou no grupo, e um fato aleatório sobre você
4. Fazer commit e push
5. Abrir PR para a main com título: `[Aula 1] Apresentação - Seu Nome`

### Entregável
> Pull Request aberto no GitHub com o arquivo `apresentacao.md` na sua branch, aguardando review de outro trainee.

---

## Aula 2 — Eletrônica Básica e Ferramentas

### Objetivos
- Dominar os conceitos fundamentais de circuitos elétricos
- Usar multímetro para medir tensão, corrente e verificar continuidade
- Montar circuitos na protoboard sem queimar componentes

### Conteúdo
1. Grandezas fundamentais: tensão (V), corrente (A), resistência (Ω), potência (W)
2. Lei de Ohm: `V = R × I` — e como usar na prática
3. Circuitos em série vs. paralelo: diferença de comportamento
4. Protoboard: como funciona a ligação interna (linhas e barramentos)
5. Resistores: código de cores e leitura de valores
6. LEDs: polaridade (anodo/catodo), tensão de operação típica (~2-3V), resistor de proteção obrigatório
7. Multímetro: medir tensão DC, resistência, continuidade
8. Conceito de GND como referência comum do circuito

### Prática
1. Calcular o resistor correto para um LED de 3V alimentado por 5V (Arduino)
2. Montar o circuito na protoboard e verificar que o LED acende
3. Medir a tensão nos terminais do LED e do resistor com o multímetro
4. Montar divisor de tensão com dois resistores e medir a tensão no ponto médio

### Entregável
> Foto ou vídeo do circuito montado com medição no multímetro, publicado em `seu-nome/aula02/relatorio.md` via PR. O relatório deve mostrar os cálculos feitos para escolha do resistor.

---

## Aula 3 — Microcontroladores e Arduino

### Objetivos
- Entender o que é um microcontrolador e por que usamos no barco
- Configurar ambiente de desenvolvimento (PlatformIO)
- Escrever, compilar e enviar o primeiro programa ao Arduino

### Conteúdo
1. Microcontrolador vs. processador: diferenças e casos de uso
2. Por que Arduino no barco? (custo, comunidade, prototipagem rápida)
3. Anatomia do Arduino Nano: MCU ATmega328P, regulador de tensão, cristal, pinos digitais/analógicos
4. Arduino IDE vs. PlatformIO: por que PlatformIO em projetos reais (versionamento, bibliotecas, multi-placa)
5. Estrutura obrigatória: `setup()` executa uma vez, `loop()` executa indefinidamente
6. GPIO digital: `pinMode(pin, OUTPUT)`, `digitalWrite(pin, HIGH/LOW)`, `digitalRead(pin)`
7. Temporização: `delay(ms)` — simples mas bloqueia o processador
8. `millis()` — tempo não-bloqueante (preferido em produção)
9. Serial Monitor: `Serial.begin(9600)`, `Serial.println()` para debug

### Prática
1. Piscar LED no pino 13 (onboard) com `delay()`, período de 1 segundo
2. Reescrever o pisca-LED usando `millis()` sem nenhum `delay()`
3. Imprimir no Serial Monitor a cada ciclo: tempo decorrido e estado do LED

### Entregável
> Código em `seu-nome/aula03/` com as duas versões (delay e millis). No `README.md` da pasta, explicar com suas palavras a diferença entre as duas abordagens e quando usar cada uma.

---

## Aula 4 — Saídas Digitais, PWM e Atuadores

### Objetivos
- Entender PWM e como ele simula saída analógica em sistema digital
- Controlar um servo motor via código (representa o leme do barco)
- Entender como um ESC controla motor brushless (propulsão)

### Conteúdo
1. Limitação do sistema digital: só HIGH ou LOW — como gerar tensões intermediárias?
2. PWM: duty cycle, frequência, período — `analogWrite(pin, 0–255)`
3. Pinos PWM no Arduino Nano (marcados com `~`)
4. Servo motor: 3 fios (VCC, GND, sinal), sinal PWM de 1000–2000µs determina posição
5. Biblioteca `Servo.h`: `servo.attach(pin)`, `servo.write(angulo)`
6. ESC (Electronic Speed Controller): armar, sinal idêntico ao servo, controla rotação do motor brushless
7. Relação direta com o barco: servo = leme, ESC + motor brushless = propulsão

### Prática
1. Controlar posição do servo enviando ângulo pelo Serial Monitor
2. Varrer o servo automaticamente de 0° a 180° e de volta
3. **Desafio:** receber comandos de texto ("esquerda", "direita", "centro") pelo Serial e mover o servo para os ângulos correspondentes (leme simulado)

### Entregável
> Código em `seu-nome/aula04/` com o controle de servo funcional. No PR, incluir um vídeo ou GIF curto do servo se movendo em resposta aos comandos.

---

## Aula 5 — Entradas Analógicas e Sensores de Bordo

### Objetivos
- Ler sensores analógicos com o ADC do Arduino
- Converter valores brutos (0–1023) para grandezas reais (V, A, °C)
- Trabalhar com os sensores reais usados no barco

### Conteúdo
1. ADC: conversor analógico-digital, resolução de 10 bits → 0 a 1023 mapeado de 0V a 5V
2. `analogRead(A0..A5)` — pinos analógicos do Arduino
3. Função `map(x, in_min, in_max, out_min, out_max)` para remapeamento
4. Sensor de tensão: divisor resistivo + fórmula de conversão
5. Sensor de corrente ACS712 / INA219: princípio de funcionamento (efeito Hall)
6. Sensor de temperatura: NTC (termistor, equação de Steinhart-Hart) e DS18B20 (protocolo 1-Wire, biblioteca `OneWire`)
7. Filtro de média simples: buffer circular de N amostras para reduzir ruído

### Prática
1. Ler potenciômetro no A0 e exibir a tensão equivalente (em Volts) no Serial Monitor
2. Ler sensor de temperatura e exibir em °C
3. **Desafio:** implementar filtro de média com buffer de 10 amostras e comparar leitura filtrada vs. bruta

### Entregável
> Código em `seu-nome/aula05/` lendo pelo menos dois sensores diferentes. No `relatorio.md`, incluir tabela com leituras brutas e convertidas, mostrando que a conversão está correta.

---

## Aula 6 — Comunicação Serial e I2C

### Objetivos
- Compreender por que protocolos de comunicação existem
- Usar I2C para conectar módulos externos ao Arduino
- Exibir dados de sensores em display OLED

### Conteúdo
1. Por que precisamos de protocolos? (múltiplos dispositivos, menos fios, distância)
2. UART/Serial: TX, RX, baud rate — já usamos com o PC via USB
3. I2C: SDA + SCL, endereços (0x00–0x7F), múltiplos dispositivos no mesmo barramento
4. SPI: MOSI, MISO, SCK, CS — quando preferir sobre I2C
5. Biblioteca `Wire.h`: `Wire.begin()`, `Wire.beginTransmission()`, `Wire.write()`, `Wire.endTransmission()`
6. Display OLED SSD1306 128×64 via I2C: biblioteca `Adafruit_SSD1306`
7. Escanear barramento I2C para descobrir endereços de módulos desconhecidos

### Prática
1. Rodar scanner I2C e anotar endereços dos dispositivos conectados
2. Exibir no display OLED as leituras de sensores da Aula 5 (tensão e temperatura)
3. **Desafio:** criar tela de painel mostrando tensão, temperatura e corrente simultaneamente, alternando entre páginas de informação

### Entregável
> Código em `seu-nome/aula06/` com display OLED funcional. Foto do display em funcionamento no PR.

---

## Aula 7 — Rádio Controle e Telemetria

### Objetivos
- Entender o funcionamento de um sistema RC (transmissor/receptor)
- Ler sinais do receptor no Arduino
- Integrar controle RC com servo (leme) e implementar failsafe

### Conteúdo
1. Sistema RC: transmissor, receptor, canais — como o sinal viaja
2. Sinal PWM do receptor: período fixo de 20ms, pulso de 1000–2000µs indica posição do joystick
3. `pulseIn(pin, HIGH, timeout)` para medir largura de pulso
4. Biblioteca `PinChangeInterrupt` para leitura não-bloqueante de múltiplos canais
5. Mapeamento: `map(pulso, 1000, 2000, 0, 180)` → ângulo do servo
6. Failsafe: o que acontece quando o sinal RC é perdido? (timeout no `pulseIn`, posição segura)
7. Introdução à telemetria: envio de dados de volta para a base via rádio serial (ex: HC-12)

### Prática
1. Ler canal 1 do receptor e imprimir largura do pulso no Serial Monitor
2. Controlar posição do servo com o joystick do transmissor
3. **Desafio:** implementar failsafe — se perder sinal por mais de 500ms, centralizar leme (90°) e zerar ESC

### Entregável
> Código em `seu-nome/aula07/` com controle RC funcional e failsafe implementado. Vídeo do servo respondendo ao transmissor, com demonstração do failsafe.

---

## Aula 8 — Esquemáticos e PCB com KiCad

### Objetivos
- Entender o fluxo completo: ideia → esquemático → PCB → fabricação
- Desenhar um esquemático no KiCad
- Gerar arquivos Gerber prontos para fábrica

### Conteúdo
1. Por que documentar em esquemático? (reprodutibilidade, revisão, fabricação)
2. Fritzing (prototipagem) vs. KiCad (produção) — quando usar cada um
3. KiCad: estrutura do projeto, Schematic Editor, PCB Editor
4. Símbolos (esquemático) vs. Footprints (PCB) — diferença crucial
5. Netlists: como o esquemático alimenta o roteamento
6. Roteamento manual de trilhas: clearance mínimo, largura por corrente
7. Ground fill (plano de cobre): por que usar e como fazer
8. Geração de Gerber e drill files (`.gbr`, `.drl`) para envio à fábrica
9. BOM (Bill of Materials): lista de componentes gerada automaticamente

### Prática
1. Desenhar esquemático do circuito da Aula 2 (LED + resistor + alimentação 5V)
2. Associar footprints (resistor 0805, LED through-hole) e gerar layout de PCB
3. **Desafio:** desenhar esquemático do divisor de tensão para leitura da bateria do barco

### Entregável
> Projeto KiCad em `seu-nome/aula08/` com esquemático e layout mínimo. Screenshot do PCB e do esquemático no PR.

---

## Aula 9 — Projeto Final: Sistema Embarcado do Barco

### Objetivos
- Integrar todos os conhecimentos em um subsistema funcional e documentado
- Realizar code review em equipe (aprender a revisar e receber feedback)
- Apresentar o subsistema para a equipe

### Conteúdo
1. Arquitetura elétrica do barco: visão dos subsistemas e como se conectam
2. Boas práticas de código embarcado: sem `delay()` em produção, watchdog timer, tratamento de perda de sinal
3. Code review: como abrir uma PR com descrição clara, como comentar de forma construtiva
4. Documentação técnica: estrutura de um README de subsistema (propósito, hardware necessário, diagrama de ligação, como compilar)

### Subsistemas disponíveis (cada trainee escolhe um)

| Subsistema | Descrição |
|------------|-----------|
| **Sensor de Tensão** | Leitura da bateria, alerta de tensão baixa, log serial |
| **Sensor de Corrente** | Monitoramento de consumo com INA219 via I2C |
| **Sensor de Temperatura** | Temperatura do motor/eletrônica com DS18B20, alerta por threshold |
| **Painel (Dashboard)** | Display OLED consolidando tensão, corrente e temperatura |
| **Controle RC** | Receptor + servo (leme) + ESC com failsafe completo |

### Entregáveis do Projeto Final
1. Código completo em `seu-nome/{subsistema}/src/main.cpp` usando PlatformIO
2. `seu-nome/{subsistema}/README.md` com:
   - Descrição do subsistema
   - Lista de componentes (BOM simplificada)
   - Diagrama de ligação (foto ou Fritzing)
   - Instruções de compilação e upload
3. PR aberto com título `[Projeto Final] Subsistema - Seu Nome`, aguardando review de outro trainee
4. Review feito em pelo menos um PR de colega (comentários construtivos)
5. Apresentação oral de 5 minutos para a equipe: o que fez, como funciona, o que aprendeu


---

## Ferramentas e Instalações Necessárias

Instalar antes da Aula 1:
- [Git](https://git-scm.com/download/win)
- Conta no [GitHub](https://github.com)
- [VS Code](https://code.visualstudio.com/) + extensão PlatformIO

Instalar antes da Aula 8:
- [KiCad 8.x](https://www.kicad.org/download/)
