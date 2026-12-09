# xerfire-prototipo
/*
 * PROYECTO: XERFIRE - Sistema Preventivo de Incendios Eléctricos
 * EQUIPO 5 - UPAO
 * Lógica: Semáforo 3 estados (Verde / Ámbar silencioso / Rojo + Sirena 85dB),
 *         confirmación de 3 segundos, corte preventivo por relé y botón silenciador.
 */

// Pines de sensores y actuadores
const int PIN_CORRIENTE  = A0; // Sensor de corriente ACS712
const int PIN_TEMP       = A1; // Sensor de temperatura LM35
const int LED_VERDE      = 2;  // Estado seguro
const int LED_AMARILLO   = 3;  // Alerta temprana preventiva (silenciosa)
const int LED_ROJO       = 4;  // Peligro crítico
const int BUZZER         = 5;  // Alarma sonora (85 dB)
const int RELE           = 6;  // Módulo relé de corte preventivo
const int BOTON_SILENCIO = 7;  // Botón silenciador / reinicio (conectado a GND)

// Umbrales calibrados para demostración segura
const float TEMP_AMBAR      = 35.0; // °C - Advertencia de calentamiento
const float TEMP_ROJO       = 45.0; // °C - Peligro crítico (>45 °C)
const float CORRIENTE_AMBAR = 3.0;  // Amperios - Carga alta
const float CORRIENTE_ROJO  = 5.0;  // Amperios - Sobrecarga crítica

// Variables de control
unsigned long tiempoInicioPeligro = 0;
bool corteActivado    = false;
bool alarmaSilenciada = false;

void setup() {
  Serial.begin(9600);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_AMARILLO, OUTPUT);
  pinMode(LED_ROJO, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(RELE, OUTPUT);
  pinMode(BOTON_SILENCIO, INPUT_PULLUP);

  // Relé Activo-BAJO: LOW permite el paso normal de energía
  digitalWrite(RELE, LOW);
  estadoVerde();
  Serial.println("=== XERFIRE INICIADO: Monitoreo Activo ===");
}

void loop() {
  // 1. Lectura de temperatura (LM35: 10mV por °C)
  float voltajeTemp = analogRead(PIN_TEMP) * (5.0 / 1023.0);
  float temperatura = voltajeTemp * 100.0;

  // 2. Lectura de corriente (ACS712 20A: sensibilidad 100mV/A)
  float voltajeCorr = analogRead(PIN_CORRIENTE) * (5.0 / 1023.0);
  float corriente = abs((voltajeCorr - 2.5) / 0.100);

  // 3. Revisar botón silenciador / reinicio
  if (digitalRead(BOTON_SILENCIO) == LOW && corteActivado) {
    if (temperatura < TEMP_AMBAR && corriente < CORRIENTE_AMBAR) {
      // Si ya se desconectó la carga y bajó el calor, reinicia el sistema
      corteActivado = false;
      alarmaSilenciada = false;
      tiempoInicioPeligro = 0;
      digitalWrite(RELE, LOW);
      Serial.println(">> Sistema reiniciado tras despejar el peligro.");
    } else {
      // Si aún hay peligro, silencia la sirena manteniendo LED Rojo y corte
      alarmaSilenciada = true;
      Serial.println(">> Alarma silenciada por el usuario. Desconecte artefactos.");
    }
    delay(300); // Antirrebote
  }

  // Mostrar datos en Monitor Serie
  Serial.print("Temp: "); Serial.print(temperatura, 1);
  Serial.print(" C | Corriente: "); Serial.print(corriente, 2);
  Serial.println(" A");

  // 4. Si el corte ya se ejecutó, mantener estado Rojo hasta reinicio seguro
  if (corteActivado) {
    estadoRojo();
    delay(200);
    return;
  }

  // 5. Evaluación de riesgo con ventana de confirmación de 3 segundos
  if (temperatura >= TEMP_ROJO || corriente >= CORRIENTE_ROJO) {
    if (tiempoInicioPeligro == 0) {
      tiempoInicioPeligro = millis();
    }
    if (millis() - tiempoInicioPeligro >= 3000) {
      corteActivado = true;
      digitalWrite(RELE, HIGH); // Ejecuta el corte preventivo
      estadoRojo();
      Serial.println("!! PELIGRO CRITICO: Corte preventivo activado !!");
    } else {
      estadoAmbar();
    }
  } 
  else if (temperatura >= TEMP_AMBAR || corriente >= CORRIENTE_AMBAR) {
    tiempoInicioPeligro = 0;
    estadoAmbar();
  } 
  else {
    tiempoInicioPeligro = 0;
    estadoVerde();
  }

  delay(200);
}

void estadoVerde() {
  digitalWrite(LED_VERDE, HIGH);
  digitalWrite(LED_AMARILLO, LOW);
  digitalWrite(LED_ROJO, LOW);
  digitalWrite(BUZZER, LOW);
}

void estadoAmbar() {
  // Luz amarilla preventiva sin ruido para evitar rechazo por falsas alarmas
  digitalWrite(LED_VERDE, LOW);
  digitalWrite(LED_AMARILLO, HIGH);
  digitalWrite(LED_ROJO, LOW);
  digitalWrite(BUZZER, LOW);
}

void estadoRojo() {
  digitalWrite(LED_VERDE, LOW);
  digitalWrite(LED_AMARILLO, LOW);
  digitalWrite(LED_ROJO, HIGH);
  digitalWrite(BUZZER, alarmaSilenciada ? LOW : HIGH);
}
