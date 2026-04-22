# mqtt-qos-js
Gabriel Henrique Martin Castilho - 1979238
Rodrigo Paulino de Freitas - 1968972
## Last Will and Testament (LWT)
#### O que é
O **Last will** é uma mensagem de "testamento" enviada pelo broker apenas quando um dispositivo desconecta inesperadamente. Basicamente, avisa quando algo deu errado.

#### Quando utilizar?
O **LWT** deve ser utilizado em um mecanismo de **Watchdog** remoto, quando precisamos saber quando um dispositivo se desconecta, ele é a única forma do broker avisar que um dispositivo "morreu" sem se despedir.

#### Impactos em um sistema IOT
Reduz o falso-positivo de "tudo ok" quando um sensor para de funcionar silenciosamente.

## Retain Flag 
#### O que é
O **Retain Flag** reside no tópico dentro do broker e serve principalmente para que o broker guarde o **último estado conhecido** de um tópico, focando na **mensagem**, garantindo que o último valor de um tópico esteja disponível imediatamente para novos assinantes. Diferentemente do **Clean Session**, que foca no **cliente**, que funciona determinando se o broker deve "lembrar" das inscrições e mensagens pendentes de um dispositivo específico após ele desconectar.

#### Quando utilizar?
O Retain Flag é ideal em cenários que não podemos perder o último estado conhecido de um dispositivo, por exemplo, um sistema que publica parâmetros de uma configuração de firmware (intervalo de leitura de um sensor), o uso do Retain garante que se o dispositivo reiniciar, ele receba essas configurações assim que assinar o tópico novamente. 

#### Impactos em um sistema IOT
Evita "telas vazias" no dashboard, mas gasta RAM do broker se houver milhares de tópicos.