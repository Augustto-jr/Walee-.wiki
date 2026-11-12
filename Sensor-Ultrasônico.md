# montagem do sensor ultrassônico 

O sensor ultrassônico HC-SR04 mede distâncias usando ondas sonoras de alta frequência, funcionando de maneira muito parecida com a ecolocalização dos morcegos ou o sonar de um submarino. Ele emite um som inaudível para os humanos, espera esse som bater em um obstáculo e calcula a distância com base no tempo que o eco levou para voltar. 

<img width="700" height="309" alt="Robô Walee  amp;lt;3 (4)" src="https://github.com/user-attachments/assets/6a2ba8a6-441d-43db-aae2-1b35d24b43a8" />

Os 4 pinos do sensor

O módulo possui duas "cápsulas" cilíndricas na frente (uma transmite o som e a outra recebe) e quatro pinos de conexão na parte de baixo.
• VCC. É o pino de alimentação positiva do sensor, que deve ser ligado em uma fonte de 5V.
• GND. É o pino de aterramento (negativo), que fecha o circuito elétrico com a placa controladora.
• Trig (Trigger / Gatilho). É o pino que recebe o comando do microcontrolador (como um [Arduino](https://www.google.com/goto?url=CAESUgHEIkXXTqjYlTmxIoscq1Wzk1ErLwJdp5l38V0WMcKgMNSXQovSkoLqeM-EPwU0sXdRUmpCppOx54B6HXlT6QehOQceAbW8EAfbbUZlhgm1xhM)) para disparar o pulso sonoro.
• Echo (Eco). É o pino que envia um sinal de volta para o microcontrolador assim que o som retorna ao sensor.

O passo a passo do funcionamento

A comunicação entre o seu código e o sensor acontece em milissegundos seguindo esta ordem exata.
• O disparo. O microcontrolador envia um pulso elétrico rápido (de 10 microssegundos) para o pino Trig.
• A emissão. Ao receber esse sinal, o transmissor do sensor dispara 8 pulsos de ultrassom (a uma frequência de 40 kHz) no ar.
• O retorno. Quando essas ondas batem em um objeto sólido à frente, elas refletem e voltam em direção ao receptor do sensor.
• A resposta. Enquanto o som está viajando pelo ar, o pino Echo fica ligado (em nível alto). Assim que o eco atinge o receptor, o pino Echo desliga, informando o tempo exato da viagem.

Como a distância é calculada

O sensor não entrega o valor já pronto em centímetros. Ele entrega apenas o tempo de viagem do som, e o seu programa faz uma conta simples de física para descobrir a distância.
• A fórmula básica. Como sabemos que a velocidade do som no ar é de aproximadamente 340 metros por segundo (ou 0,034 cm por microssegundo), multiplicamos esse valor pelo tempo medido.
• A divisão por dois. O tempo registrado pelo pino Echo corresponde à ida e à volta da onda sonora. Por isso, dividimos o resultado final por 2 para obter apenas a distância entre o sensor e o objeto.
Resumo da fórmula: \(\text{Distância} = \frac{\text{Tempo} \times 0,034}{2}\)

Limitações importantes na prática

Ao usar esse componente em sala de aula ou em projetos, vale lembrar duas características físicas dele.
• Alcance. Ele mede com boa precisão distâncias entre 2 cm e 4 metros, com um ângulo de abertura de cerca de 15 graus.
• Superfícies. Objetos planos e rígidos (como uma parede) refletem bem o som, enquanto materiais muito macios (como espuma ou tecido) podem absorver a onda e falhar na leitura.