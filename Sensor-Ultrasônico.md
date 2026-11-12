# montagem do sensor ultrassônico 

O sensor ultrassônico HC-SR04 mede distâncias usando ondas sonoras de alta frequência, funcionando de maneira muito parecida com a ecolocalização dos morcegos ou o sonar de um submarino. Ele emite um som inaudível para os humanos, espera esse som bater em um obstáculo e calcula a distância com base no tempo que o eco levou para voltar. 

<img width="700" height="309" alt="Robô Walee  amp;lt;3 (4)" src="https://github.com/user-attachments/assets/6a2ba8a6-441d-43db-aae2-1b35d24b43a8" />

Como funciona na prática:
 
O módulo possui dois cilindros na frente que parecem olhos, mas cada um tem uma função diferente:
* Emissor (Trig): Funciona como uma caixa de som. Ele dispara um pulso ultrassônico quando recebe um comando elétrico.
* Receptor (Echo): Funciona como um microfone. Ele fica escutando o ambiente para detectar o retorno da onda sonora.