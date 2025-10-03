# SERVO.
#include <Servo.h>

Servo myServo;   // تعريف السيرفو
int servoPin = 9; // الأرجل الموصلة (أي Pin رقمي عادي)

void setup() {
  myServo.attach(servoPin); // ربط السيرفو بالرجل
}

void loop() {
  myServo.write(0);    // دوران إلى 0 درجة
  delay(1000);

  myServo.write(90);   // دوران إلى 90 درجة
  delay(1000);

  myServo.write(180);  // دوران إلى 180 درجة
  delay(1000);
}
