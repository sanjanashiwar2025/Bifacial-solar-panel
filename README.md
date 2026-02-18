# Bifacial-solar-panel
Bifacial solar panels are advanced photovoltaic modules designed to generate electricity from both the front and rear sides of the panel, thereby increasing overall energy output compared to conventional monofacial panels. They operate on the principle of the photovoltaic effect,
gh repo clone sanjanashiwar2025/Bifacial-solar-panel#include <Servo.h>

Servo servoX;  // Horizontal servo
Servo servoY;  // Vertical servo

int ldrTopLeft = A0;
int ldrTopRight = A1;
int ldrBottomLeft = A2;
int ldrBottomRight = A3;

int posX = 90; 
int posY = 90;

int threshold = 10; // Sensitivity adjustment

void setup() {
  servoX.attach(9);
  servoY.attach(10);

  servoX.write(posX);
  servoY.write(posY);

  Serial.begin(9600);
}

void loop() {

  // Read LDR values
  int TL = analogRead(ldrTopLeft);
  int TR = analogRead(ldrTopRight);
  int BL = analogRead(ldrBottomLeft);
  int BR = analogRead(ldrBottomRight);

  int avgTop = (TL + TR) / 2;
  int avgBottom = (BL + BR) / 2;
  int avgLeft = (TL + BL) / 2;
  int avgRight = (TR + BR) / 2;

  // Move Up / Down
  if(abs(avgTop - avgBottom) > threshold){
    if(avgTop > avgBottom && posY < 180){
      posY++;
    }
    else if(avgTop < avgBottom && posY > 0){
      posY--;
    }
  }

  // Move Left / Right
  if(abs(avgLeft - avgRight) > threshold){
    if(avgLeft > avgRight && posX < 180){
      posX++;
    }
    else if(avgLeft < avgRight && posX > 0){
      posX--;
    }
  }

  servoX.write(posX);
  servoY.write(posY);

  delay(20);
}
