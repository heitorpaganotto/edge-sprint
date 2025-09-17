# Projeto IoT – Passa a Bola

## Integrantes
- **Heitor Rocha Paganotto** – RM: 561595  
- **Thiago Gois** – RM: 562446  
- **Caio Alexandre Ziviani Poci** – RM: 562256  

## Link do vídeo demonstrativo
[Assista à demonstração](https://drive.google.com/drive/folders/1r1-9CJM5vkU4Si9UFycB27Y2gpmEFfxp?usp=sharing)

---

## Descrição do Projeto
O projeto **“Passa a Bola”** utiliza dispositivos IoT para monitoramento em tempo real de métricas de atletas, permitindo automação e análise de desempenho.  
As métricas coletadas incluem:  

- Temperatura corporal  
- Batimentos cardíacos  
- Oxigenação (SpO2)  
- Passos  
- Chutes  
- Distância percorrida  
- Velocidade  

Os dados são enviados automaticamente para a plataforma **ThingSpeak**, que armazena e exibe gráficos em tempo real.

---

## Arquitetura Proposta

[Sensor DHT22]       [Sensores Simulados]
        \                   /
         \                 /
          \               /
         [ESP32 IoT Device]
                |
                | WiFi / HTTP
                v
        [ThingSpeak Platform]
                |
                v
        [Dashboard Gráficos]



### Explicação da Arquitetura
1. **Dispositivos IoT:** ESP32 conectado a sensores físicos (DHT22) e sensores simulados para batimentos, SpO2, passos, chutes, distância e velocidade.  
2. **Rede de Comunicação:** WiFi e protocolo HTTP para envio de dados a cada 15 segundos.  
3. **Plataforma de Gerenciamento:** ThingSpeak recebe, armazena e exibe gráficos dos dados em tempo real, permitindo análise de desempenho.  

---

## Recursos Necessários
- ESP32 ou placa compatível  
- Sensor DHT22 (temperatura e umidade)  
- Conexão WiFi  
- IDE Arduino ou PlatformIO  
- Conta no ThingSpeak  

---

## Link do vídeo demonstrativo
[Assista à demonstração](https://wokwi.com/projects/442305826637305857)

