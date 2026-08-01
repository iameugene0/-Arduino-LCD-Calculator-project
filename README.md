# -Arduino-LCD-Calculator-project
A code forn Arduino LCD Calculator

#include <Wire.h>
#include <LCD_I2C.h>
#include <Keypad.h>

// Initialize LCD (Address 0x27, 16 columns, 2 rows)
LCD_I2C lcd(0x27, 16, 2);

// Keypad Configuration
const byte ROWS = 4; 
const byte COLS = 4; 

char keys[ROWS][COLS] = {
  {'1','2','3','+'},
  {'4','5','6','-'},
  {'7','8','9','*'},
  {'C','0','=','/'}
};

// Connect keypad ROW0, ROW1, ROW2, ROW3 to Arduino pins
byte rowPins[ROWS] = {9, 8, 7, 6}; 
// Connect keypad COL0, COL1, COL2, COL3 to Arduino pins
byte colPins[COLS] = {5, 4, 3, 2}; 

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

// Calculator Variables
String num1 = "";
String num2 = "";
char op = ' ';
bool isSecondNumber = false;

void setup() {
  lcd.begin();
  lcd.backlight();
  lcd.print("Arduino Calc");
  delay(1500);
  lcd.clear();
}

void loop() {
  char key = keypad.getKey();

  if (key) {
    // 1. Handle Clear Key ('C')
    if (key == 'C') {
      resetCalc();
    } 
    // 2. Handle Operator Keys (+, -, *, /)
    else if (key == '+' || key == '-' || key == '*' || key == '/') {
      if (num1.length() > 0) {
        op = key;
        isSecondNumber = true;
        lcd.setCursor(0, 1);
        lcd.print(op);
      }
    } 
    // 3. Handle Equals Key ('=')
    else if (key == '=') {
      if (num1.length() > 0 && num2.length() > 0) {
        long n1 = num1.toInt();
        long n2 = num2.toInt();
        long result = 0;
        bool error = false;

        switch (op) {
          case '+': result = n1 + n2; break;
          case '-': result = n1 - n2; break;
          case '*': result = n1 * n2; break;
          case '/': 
            if (n2 != 0) {
              result = n1 / n2;
            } else {
              error = true;
            }
            break;
        }

        lcd.clear();
        if (error) {
          lcd.print("Err: Div by 0");
        } else {
          lcd.print("Ans: ");
          lcd.print(result);
        }
      }
    } 
    // 4. Handle Number Input (0-9)
    else {
      if (!isSecondNumber) {
        num1 += key;
        lcd.setCursor(0, 0);
        lcd.print(num1);
      } else {
        num2 += key;
        lcd.setCursor(2, 1);
        lcd.print(num2);
      }
    }
  }
}

// Helper function to reset all variables and clear the LCD
void resetCalc() {
  num1 = "";
  num2 = "";
  op = ' ';
  isSecondNumber = false;
  lcd.clear();
}
