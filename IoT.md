Dette forløb havde to dele.

Første del bestod af en fysisk opsætning til vores IoT-system. 
Den indeholder en Arduino, en Raspberry Pi og en Kerlink, samt vores egne pc'er. 
Vi brugte ChirpStack, som er en LoRaWAN-netværksserver. Den kørte på vores Raspberry Pi, hvor vi opsatte et miljø med Docker Compose. 
Kerlink fungerede som vores gateway, og vi installerede ChirpStacks MQTT Forward og Gateway Bridge, så det kunne kommunikere med vores ChirpStack-netværksserver. 
Vi brugte Arduino med The Things UNO som en enhed. Vi udviklede et program i Arduino IDE, som sendte krypterede data gennem vores gateway til vores server.

Anden del var at skrive dokumentation om den teoretiske del af vores forløb for at demonstrere vores forståelse, sammen med en kort forklaring af vores eget setup.
[IOT dokumentation](https://docs.google.com/document/d/1piZo3GWtf_ZqOni4kcKAgSUWR7zzElKToIYcglSqpNw/edit#heading=h.fc86ammek99o)