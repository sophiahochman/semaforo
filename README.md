# 🚦 Semáforo com LCD  

## 📘 Descrição do Projeto  

O **Semáforo com LCD** é um sistema desenvolvido com **Arduino Uno** que simula o funcionamento de um semáforo real, utilizando três LEDs (vermelho, amarelo e verde) e um **display LCD I2C 16x2**.  

O projeto tem como objetivo demonstrar, de forma didática, os conceitos de **Programação Orientada a Objetos (POO)** em C++, além do uso de **ponteiros** e **componentes eletrônicos básicos** em um circuito embarcado.  

O funcionamento consiste na alternância sequencial das luzes — **vermelho, amarelo e verde** — com tempos específicos para cada cor. O LCD exibe mensagens correspondentes a cada estado do semáforo, sendo:  
- 🔴 “PARE” quando o LED vermelho está aceso;  
- 🟡 “ATENÇÃO” quando o LED amarelo está aceso;  
- 🟢 “SIGA” quando o LED verde está aceso.  

Esse projeto reforça a integração entre hardware e software, além de aplicar conceitos fundamentais de abstração e encapsulamento.  


## ⚙️ Materiais Utilizados  

| Componente                        | Quantidade | Função                         | Especificações |
| --------------------------------- | ---------- | ------------------------------ | -------------- |
| LED vermelho                      | 1          | Indica “PARE”                  | 5mm, 2V        |
| LED amarelo                       | 1          | Indica “ATENÇÃO”               | 5mm, 2V        |
| LED verde                         | 1          | Indica “SIGA”                  | 5mm, 2V        |
| Resistores                        | 3          | Proteção dos LEDs              | 220Ω           |
| Display LCD I2C                   | 1          | Exibe mensagens do sistema     | Endereço 0x27  |
| Jumpers macho-macho e macho-fêmea | Vários     | Conexões elétricas             | —              |
| Protoboard                        | 1          | Montagem do circuito           | —              |
| Arduino Uno                       | 1          | Microcontrolador principal     | —              |
| Cabo USB                          | 1          | Alimentação e upload do código | —              |


## 🛠️ Etapas da Montagem  

1. Insira os três LEDs (vermelho, amarelo e verde) na protoboard.  
2. Conecte um resistor de 220 Ω ao terminal positivo (perna maior) de cada LED.  
3. Ligue a outra ponta do resistor a uma linha da protoboard que será conectada aos pinos do Arduino.  
4. Conecte o terminal negativo (perna menor) de cada LED ao **GND**.  
5. Utilize jumpers para ligar cada resistor aos pinos digitais do Arduino:  
   - LED vermelho → pino **10**  
   - LED amarelo → pino **11**  
   - LED verde → pino **12**  
6. Conecte o **display LCD I2C** diretamente ao Arduino com jumpers macho-fêmea:  
   - **VCC → 5V**  
   - **GND → GND**  
   - **SDA → A4**  
   - **SCL → A5**  
7. Conecte o **Arduino Uno** ao computador por meio do **cabo USB**.  
8. Faça o upload do código para o microcontrolador.  

🎬 [Clique aqui para assistir à demonstração.](https://drive.google.com/file/d/1OaOa-Tyc43GrOEN9zRvaMqTliGCHU9uQ/view?usp=drive_link)  
🎬 [Clique aqui para ver imagem de demonstração.](https://drive.google.com/file/d/1UrKE6b2eYiQ5YwaEf_52LkKh7ZprI_it/view?usp=drive_link )  
🎬 [Clique aqui para ver imagem de demonstração.](https://drive.google.com/file/d/19JTal9zxmRHWwFo2YX3eKZz5y6LoEgDP/view?usp=drive_link)  

## 💻 Código

```
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

class Semaforo {
  private:
    int* leds[3];
    LiquidCrystal_I2C* lcd;
  public:
    Semaforo(int* pVermelho, int* pAmarelo, int* pVerde, LiquidCrystal_I2C* pLcd) {
      leds[0] = pVermelho;
      leds[1] = pAmarelo;
      leds[2] = pVerde;
      lcd = pLcd;
    }
    void iniciar() {
      pinMode(*leds[0], OUTPUT);
      pinMode(*leds[1], OUTPUT);
      pinMode(*leds[2], OUTPUT);
      lcd->init();
      lcd->backlight();
    }
    void vermelho() {
      digitalWrite(*leds[0], HIGH);
      digitalWrite(*leds[1], LOW);
      digitalWrite(*leds[2], LOW);
      lcd->clear();
      lcd->setCursor(4, 0);
      lcd->print("PARE");
      delay(6000);
    }
    void amarelo() {
      digitalWrite(*leds[0], LOW);
      digitalWrite(*leds[1], HIGH);
      digitalWrite(*leds[2], LOW);
      lcd->clear();
      lcd->setCursor(3, 0);
      lcd->print("ATENCAO");
      delay(2000);
    }
    void verde() {
      digitalWrite(*leds[0], LOW);
      digitalWrite(*leds[1], LOW);
      digitalWrite(*leds[2], HIGH);
      lcd->clear();
      lcd->setCursor(4, 0);
      lcd->print("SIGA");
      delay(4000);
    }
};

// Pinos dos LEDs
int pinoVermelho = 10;
int pinoAmarelo  = 11;
int pinoVerde    = 12;

// Endereço mais comum do LCD I2C é 0x27 (pode ser 0x3F em alguns casos)
LiquidCrystal_I2C lcd(0x27, 16, 2);

Semaforo semaforo(&pinoVermelho, &pinoAmarelo, &pinoVerde, &lcd);

void setup() {
  semaforo.iniciar();
}

void loop() {
  semaforo.vermelho();
  semaforo.amarelo();
  semaforo.verde();
}

```

O código utiliza uma classe `Semaforo`, que organiza o comportamento do sistema por meio de métodos que controlam cada estágio da sinalização:  

- `vermelho()` → Acende o LED vermelho e exibe “PARE” no LCD.  
- `amarelo()` → Acende o LED amarelo e exibe “ATENÇÃO” no LCD.  
- `verde()` → Acende o LED verde e exibe “SIGA” no LCD.  

Além disso, o código emprega **ponteiros** para os pinos dos LEDs e integra o uso da biblioteca **LiquidCrystal_I2C**, responsável pela comunicação com o display.  

## 🧩 Funcionamento  

O semáforo alterna automaticamente entre os estados de forma cíclica, com tempos definidos para cada cor:  

| Cor         | Mensagem no LCD | Duração    |
| ------------ | ---------------- | ----------- |
| 🔴 Vermelho  | “PARE”           | 6 segundos  |
| 🟡 Amarelo   | “ATENÇÃO”        | 2 segundos  |
| 🟢 Verde     | “SIGA”           | 4 segundos  |

Durante a execução, o display LCD atualiza a mensagem conforme o LED ativo, simulando o comportamento visual de um semáforo real.  

## 🎥 Demonstração  

Um vídeo demonstrando o funcionamento do projeto pode ser acessado pelo link abaixo:  
🎬 [Clique aqui para assistir à demonstração.](https://drive.google.com/file/d/1W9n6XKw4sJJyTYkMrqkxM5XNALEZBwFr/view?usp=drive_link)  

O vídeo mostra:  
- O funcionamento das três luzes (vermelho, amarelo e verde).  
- As mensagens exibidas no display LCD correspondentes a cada estado.  
