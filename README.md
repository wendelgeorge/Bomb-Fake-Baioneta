# Bomb-Fake-Baioneta
Projeto de Bomba Fake para uso em Operações/jogos de Airsoft

Criar uma bomba fake para Airsoft usando Arduino pode ser um ótimo projeto para tornar os jogos mais imersivos. A bomba terá modos de jogo como Search & Destroy, Sabotage e Domination, e será equipada com um display, buzzer, LEDs, relé, teclado matricial, bateria 18650 e outros componentes.

📌 Funcionalidades:
Modo Search & Destroy (S&D):


Um time planta a bomba, o outro deve desarmá-la antes do tempo acabar.
Código de desarme necessário.
Se o tempo acabar sem desarme, a bomba "explode" (som de buzzer e luzes piscando).
Modo Sabotage:


A bomba pode ser ativada e desativada várias vezes.
O time adversário pode cortar a energia desligando um relé.
Modo Domination:


Captura de pontos por meio de tempo.
O time deve manter a bomba ativada por um período para ganhar.

📌 Componentes Necessários:
Eletrônicos:
Arduino Uno ou Nano
Bateria 18650 + suporte
Teclado matricial 4x4
Display LCD 16x2 com I2C
Buzzer ativo
LEDs (vermelho, verde, azul)
Resistores (330Ω para LEDs)
Relé 5V
Botão tipo push-button
Módulo RTC DS3231 (opcional, para precisão de tempo)

📌 Esquema de Ligação
Aqui está um esquema geral de como conectar os componentes:
Display LCD I2C


SDA → A4
SCL → A5
VCC → 5V
GND → GND
Teclado Matricial 4x4


Linhas: pinos 2, 3, 4, 5 no Arduino
Colunas: pinos 6, 7, 8, 9 no Arduino
Buzzer


Pino positivo no D10
Negativo no GND
LEDs


Verde → Pino 11 (Indica desarmamento bem-sucedido)
Vermelho → Pino 12 (Indica que a bomba foi armada)
Azul → Pino 13 (Usado para efeitos)
Relé


Sinal (IN) → Pino A0
VCC → 5V
GND → GND
Saída → Pode ser usada para desativar a bomba cortando a energia

----------------------------------------------------------------------------

📌 Código para Arduino
Segue um código base para a bomba Airsoft:
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Keypad.h>

#define BUZZER 10
#define LED_VERDE 11
#define LED_VERMELHO 12
#define LED_AZUL 13
#define RELE A0

LiquidCrystal_I2C lcd(0x27, 16, 2);

const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};
byte rowPins[ROWS] = {2, 3, 4, 5};
byte colPins[COLS] = {6, 7, 8, 9};
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

int tempoBomba = 30;  // Tempo padrão em segundos para a contagem regressiva
bool bombaAtivada = false;
String senhaDesarme = "1234";
String inputSenha = "";

void setup() {
  pinMode(BUZZER, OUTPUT);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_VERMELHO, OUTPUT);
  pinMode(LED_AZUL, OUTPUT);
  pinMode(RELE, OUTPUT);
  
  lcd.begin();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Airsoft Bomb");
  delay(2000);
  lcd.clear();
}

void loop() {
  if (!bombaAtivada) {
    lcd.setCursor(0, 0);
    lcd.print("Press A para armar");
    char key = keypad.getKey();
    if (key == 'A') {
      iniciarModo();
    }
  } else {
    char key = keypad.getKey();
    if (key) {
      inputSenha += key;
      if (inputSenha.length() >= 4) {
        verificarSenha();
      }
    }
  }
}

void iniciarModo() {
  bombaAtivada = true;
  lcd.clear();
  lcd.print("Bomba Ativada!");
  digitalWrite(LED_VERMELHO, HIGH);
  for (int i = tempoBomba; i > 0; i--) {
    lcd.setCursor(0, 1);
    lcd.print("Tempo: ");
    lcd.print(i);
    lcd.print("s ");
    delay(1000);
    if (!bombaAtivada) return;
  }
  explodirBomba();
}

void verificarSenha() {
  if (inputSenha == senhaDesarme) {
    desarmarBomba();
  } else {
    lcd.clear();
    lcd.print("Senha errada!");
    delay(1000);
    lcd.clear();
  }
  inputSenha = "";
}

void desarmarBomba() {
  bombaAtivada = false;
  lcd.clear();
  lcd.print("Bomba desarmada!");
  digitalWrite(LED_VERDE, HIGH);
  digitalWrite(LED_VERMELHO, LOW);
  digitalWrite(BUZZER, LOW);
  delay(3000);
  digitalWrite(LED_VERDE, LOW);
  lcd.clear();
}

void explodirBomba() {
  lcd.clear();
  lcd.print("BOOM! EXPLODIU");
  for (int i = 0; i < 5; i++) {
    digitalWrite(LED_AZUL, HIGH);
    digitalWrite(BUZZER, HIGH);
    delay(300);
    digitalWrite(LED_AZUL, LOW);
    digitalWrite(BUZZER, LOW);
    delay(300);
  }
  bombaAtivada = false;
  lcd.clear();
}

-------------------------------------------------------------------

📌 Como Funciona o Código:
No início, a bomba está desativada e pede para pressionar 'A' para ativar.
Modo Ativado:
Começa uma contagem regressiva no display LCD.
O LED vermelho acende, indicando que a bomba está ativa.
Se o tempo acabar antes da senha ser inserida, a bomba "explode" (buzzer + piscando LEDs).
Desarme:
O jogador deve digitar a senha correta (1234) no teclado matricial.
Se estiver correta, o LED verde acende e o buzzer para.
Se errar, a mensagem "Senha Errada" aparece e é necessário tentar novamente.

📌 Melhorias Possíveis
Implementar múltiplos modos (exemplo: permitir seleção entre S&D, Sabotage e Domination com botões).
Adicionar controle remoto via rádio para ativar/desativar a bomba.
Integrar um sensor de impacto para desativação ao ser atingida por um tiro de Airsoft.

Com esse projeto, suas partidas de Airsoft ficarão muito mais realistas e emocionantes! 🎯💥 Caso precise de mais ajustes ou personalizações, só avisar! 🚀


Exemplo de um projeto pronto:

https://wokwi.com/projects/377940705661273089

