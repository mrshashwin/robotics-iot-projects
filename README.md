# robotics-iot-projects
My Electronics and Communication Engineering projects, including ESP32, Arduino, Robotics, IoT, and embedded systems.

#include <WiFi.h>
#include <WebServer.h>
#include <ESP32Servo.h>

// ======================================
// WIFI
// ======================================

const char* ssid = "Gas_Robot";
const char* password = "12345678";

WebServer server(80);

// ======================================
// PIN DEFINITIONS - ESP32 WROOM 32
// ======================================

#define MQ6_PIN 34
#define MQ8_PIN 35

#define TRIG_PIN 27
#define ECHO_PIN 26

#define SERVO_PIN 23
#define BUZZER_PIN 5

#define ENA 16
#define IN1 17
#define IN2 18

#define IN3 21
#define IN4 22
#define ENB 19

// ======================================
// GAS THRESHOLDS
// DEMONSTRATION VALUES ONLY
// ======================================

int MQ6_THRESHOLD = 1800;
int MQ8_THRESHOLD = 1800;

// ======================================
// VARIABLES
// ======================================

Servo scanner;

int mq6Value = 0;
int mq8Value = 0;

float distanceCM = -1;

bool gasAlarm = false;
bool robotEnabled = false;

String robotMode = "AUTO";
String robotStatus = "ROBOT OFF";

String manualDirection = "STOP";

int servoAngle = 90;

unsigned long lastSensorRead = 0;

// ======================================
// MOTOR CONTROL
// ======================================

void stopMotors() {

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void forward() {

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void backward() {

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void turnLeft() {

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void turnRight() {

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

// ======================================
// GAS SENSOR
// ======================================

void readGasSensors() {

  mq6Value = analogRead(MQ6_PIN);
  mq8Value = analogRead(MQ8_PIN);

  gasAlarm =
    (mq6Value >= MQ6_THRESHOLD ||
     mq8Value >= MQ8_THRESHOLD);

  digitalWrite(
    BUZZER_PIN,
    gasAlarm ? HIGH : LOW
  );
}

// ======================================
// ULTRASONIC
// ======================================

float getDistance() {

  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(3);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  long duration =
    pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0) {
    return -1;
  }

  return duration * 0.0343 / 2.0;
}

// ======================================
// SAFE WAIT
// ======================================

bool safeWait(unsigned long ms) {

  unsigned long start = millis();

  while (millis() - start < ms) {

    server.handleClient();
    readGasSensors();

    if (!robotEnabled ||
        robotMode != "AUTO" ||
        gasAlarm) {

      stopMotors();
      return false;
    }

    delay(20);
  }

  return true;
}

// ======================================
// SERVO SCANNING
// ======================================

float scanDirection(int angle) {

  stopMotors();

  servoAngle = angle;
  scanner.write(angle);

  if (!safeWait(500)) {
    return -1;
  }

  float total = 0;
  int count = 0;

  for (int i = 0; i < 3; i++) {

    if (!safeWait(70)) {
      return -1;
    }

    float d = getDistance();

    if (d > 0) {
      total += d;
      count++;
    }
  }

  if (count == 0) {
    return -1;
  }

  return total / count;
}

// ======================================
// HTML MOBILE DASHBOARD
// ======================================

void handleRoot() {

String page = R"rawliteral(
<!DOCTYPE html>
<html>
<head>

<meta name="viewport"
content="width=device-width, initial-scale=1">

<title>ESP32 Robot Controller</title>

<style>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 15px;
  font-family: Arial;
  background: #101827;
  color: white;
  text-align: center;
}

h2 {
  color: #38d9ff;
}

.card {
  background: #243247;
  padding: 17px;
  margin: 12px auto;
  border-radius: 15px;
  max-width: 450px;
}

button {
  border: none;
  padding: 15px;
  border-radius: 12px;
  color: white;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
  touch-action: none;
}

.power {
  width: 100%;
  background: #dc2626;
}

.on {
  background: #16a34a;
}

.mode {
  width: 48%;
  background: #475569;
}

.selected {
  background: #087cc1;
}

.value {
  color: #38d9ff;
  font-size: 27px;
  font-weight: bold;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.joystick {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  max-width: 310px;
  margin: auto;
}

.joystick button {
  height: 65px;
  background: #087cc1;
  font-size: 25px;
  user-select: none;
}

.stop {
  background: #dc2626 !important;
}

.status {
  font-size: 21px;
  font-weight: bold;
}

.small {
  color: #a8bbd0;
  font-size: 13px;
}

button:active {
  opacity: 0.75;
}

</style>
</head>

<body>

<h2>🤖 GAS ROBOT</h2>
<p class="small">ESP32 LIVE MOBILE CONTROLLER</p>

<div class="card">

<h3>POWER CONTROL</h3>

<button id="powerBtn"
class="power"
onclick="togglePower()">
ROBOT OFF
</button>

<p id="powerText">Robot stopped</p>

</div>

<div class="card">

<h3>CONTROL MODE</h3>

<button id="autoBtn"
class="mode selected"
onclick="setMode('AUTO')">
AUTO
</button>

<button id="manualBtn"
class="mode"
onclick="setMode('MANUAL')">
MANUAL
</button>

<p id="modeText">AUTO MODE</p>

</div>

<div class="card" id="manualPanel">

<h3>MANUAL JOYSTICK</h3>

<div class="joystick">

<div></div>

<button
onpointerdown="startMove(event,'F')"
onpointerup="stopMove()"
onpointerleave="stopMove()"
onpointercancel="stopMove()">▲</button>

<div></div>

<button
onpointerdown="startMove(event,'L')"
onpointerup="stopMove()"
onpointerleave="stopMove()"
onpointercancel="stopMove()">◀</button>

<button class="stop"
onclick="stopMove()">■</button>

<button
onpointerdown="startMove(event,'R')"
onpointerup="stopMove()"
onpointerleave="stopMove()"
onpointercancel="stopMove()">▶</button>

<div></div>

<button
onpointerdown="startMove(event,'B')"
onpointerup="stopMove()"
onpointerleave="stopMove()"
onpointercancel="stopMove()">▼</button>

<div></div>

</div>

<p class="small">
Hold an arrow to move. Release to stop.
</p>

</div>

<div class="card">

<h3>LIVE SENSOR MONITOR</h3>

<div class="grid">

<div>
<p>MQ-6 LPG</p>
<div class="value" id="mq6">--</div>
</div>

<div>
<p>MQ-8 Hydrogen</p>
<div class="value" id="mq8">--</div>
</div>

<div>
<p>Distance</p>
<div class="value" id="dist">--</div>
</div>

<div>
<p>Servo</p>
<div class="value" id="servo">90°</div>
</div>

</div>

</div>

<div class="card">

<h3>ROBOT STATUS</h3>

<div class="status" id="status">
ROBOT OFF
</div>

<p id="gasStatus">Gas status: Monitoring</p>

<p id="buzzer">Buzzer: OFF</p>

</div>

<script>

let enabled = false;
let mode = "AUTO";
let moveTimer = null;
let currentDirection = "STOP";

async function request(url) {

  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Request failed");
  }

  return response.json();
}

async function togglePower() {

  try {

    let data = await request(
      '/power?state=' + (enabled ? '0' : '1')
    );

    enabled = data.enabled;

    updateButtons();

  } catch(e) {

    alert("ESP32 connection error");

  }
}

async function setMode(value) {

  try {

    let data = await request('/mode?value=' + value);

    mode = data.mode;

    updateButtons();

    stopMove();

  } catch(e) {

    alert("Mode change failed");

  }
}

function updateButtons() {

  let p = document.getElementById('powerBtn');

  p.innerText = enabled ? "ROBOT ON" : "ROBOT OFF";

  p.className = enabled ? "power on" : "power";

  document.getElementById('powerText').innerText =
    enabled ? "Robot enabled" : "Robot stopped";

  document.getElementById('autoBtn').className =
    mode === "AUTO" ? "mode selected" : "mode";

  document.getElementById('manualBtn').className =
    mode === "MANUAL" ? "mode selected" : "mode";

  document.getElementById('modeText').innerText =
    mode + " MODE";

  document.getElementById('manualPanel').style.display =
    mode === "MANUAL" ? "block" : "none";
}

async function sendMove(direction) {

  if (!enabled || mode !== "MANUAL") return;

  await request('/move?dir=' + direction);
}

function startMove(event, direction) {

  event.preventDefault();

  if (!enabled || mode !== "MANUAL") return;

  clearInterval(moveTimer);

  currentDirection = direction;

  sendMove(direction);

  moveTimer = setInterval(() => {
    sendMove(direction);
  }, 250);
}

async function stopMove() {

  clearInterval(moveTimer);

  moveTimer = null;

  currentDirection = "STOP";

  try {
    await request('/move?dir=STOP');
  } catch(e) {}
}

async function refreshData() {

  try {

    let d = await request('/data');

    enabled = d.enabled;
    mode = d.mode;

    document.getElementById('mq6').innerText = d.mq6;
    document.getElementById('mq8').innerText = d.mq8;

    document.getElementById('dist').innerText =
      d.distance < 0 ? "No echo" : d.distance + " cm";

    document.getElementById('servo').innerText =
      d.servo + "°";

    document.getElementById('status').innerText =
      d.status;

    document.getElementById('gasStatus').innerText =
      d.gas ? "⚠ GAS ALERT" : "Gas status: Normal";

    document.getElementById('buzzer').innerText =
      d.buzzer ? "Buzzer: ON" : "Buzzer: OFF";

    updateButtons();

  } catch(e) {

    document.getElementById('status').innerText =
      "Connection Lost";

  }
}

window.addEventListener('pointerup', stopMove);
window.addEventListener('blur', stopMove);

setInterval(refreshData, 700);

refreshData();

</script>

</body>
</html>
)rawliteral";

server.send(200, "text/html", page);

}

// ======================================
// MOBILE POWER CONTROL
// ======================================

void handlePower() {

  bool newState = server.arg("state") == "1";

  robotEnabled = newState;

  if (!robotEnabled) {

    stopMotors();
    manualDirection = "STOP";
    robotStatus = "ROBOT OFF";

  } else {

    robotStatus = "ROBOT READY";
  }

  server.send(200, "application/json",
    String("{\"enabled\":") +
    (robotEnabled ? "true}" : "false}"));
}

// ======================================
// MOBILE MODE CONTROL
// ======================================

void handleMode() {

  String requested = server.arg("value");

  if (requested == "AUTO" ||
      requested == "MANUAL") {

    robotMode = requested;

    manualDirection = "STOP";

    stopMotors();

    robotStatus = robotMode + " MODE";
  }

  server.send(200, "application/json",
    "{\"mode\":\"" + robotMode + "\"}");
}

// ======================================
// MOBILE MOVEMENT
// ======================================

void handleMove() {

  String direction = server.arg("dir");

  if (!robotEnabled ||
      robotMode != "MANUAL" ||
      gasAlarm) {

    stopMotors();
    server.send(403, "application/json",
                "{\"error\":\"Movement disabled\"}");
    return;
  }

  if (direction == "F") {

    manualDirection = "FORWARD";
    forward();

  } else if (direction == "B") {

    manualDirection = "BACKWARD";
    backward();

  } else if (direction == "L") {

    manualDirection = "LEFT";
    turnLeft();

  } else if (direction == "R") {

    manualDirection = "RIGHT";
    turnRight();

  } else {

    manualDirection = "STOP";
    stopMotors();

  }

  robotStatus = manualDirection;

  server.send(200, "application/json", "{\"ok\":true}");
}

// ======================================
// LIVE SENSOR DATA
// ======================================

void handleData() {

  String json = "{";

  json += "\"mq6\":" + String(mq6Value) + ",";
  json += "\"mq8\":" + String(mq8Value) + ",";

  json += "\"distance\":" +
          String(distanceCM, 1) + ",";

  json += "\"servo\":" + String(servoAngle) + ",";

  json += "\"gas\":";
  json += gasAlarm ? "true," : "false,";

  json += "\"buzzer\":";
  json += gasAlarm ? "true," : "false,";

  json += "\"enabled\":";
  json += robotEnabled ? "true," : "false,";

  json += "\"mode\":\"" + robotMode + "\",";
  json += "\"status\":\"" + robotStatus + "\"";

  json += "}";

  server.send(200, "application/json", json);
}

// ======================================
// SETUP
// ======================================

void setup() {

  Serial.begin(115200);

  analogReadResolution(12);

  pinMode(MQ6_PIN, INPUT);
  pinMode(MQ8_PIN, INPUT);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  pinMode(BUZZER_PIN, OUTPUT);

  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  digitalWrite(ENA, HIGH);
  digitalWrite(ENB, HIGH);

  stopMotors();

  digitalWrite(BUZZER_PIN, LOW);

  scanner.setPeriodHertz(50);
  scanner.attach(SERVO_PIN, 500, 2400);

  scanner.write(90);

  WiFi.mode(WIFI_AP);
  WiFi.softAP(ssid, password);

  server.on("/", handleRoot);
  server.on("/power", handlePower);
  server.on("/mode", handleMode);
  server.on("/move", handleMove);
  server.on("/data", handleData);

  server.begin();

  Serial.println("GAS ROBOT READY");

  Serial.print("WiFi: ");
  Serial.println(ssid);

  Serial.print("Open: http://");
  Serial.println(WiFi.softAPIP());
}

// ======================================
// AUTOMATIC OBSTACLE AVOIDANCE
// ======================================

void automaticMode() {

  robotStatus = "CHECKING FRONT";

  scanner.write(90);
  servoAngle = 90;

  if (!safeWait(100)) return;

  distanceCM = getDistance();

  if (distanceCM < 0) {

    stopMotors();
    robotStatus = "ULTRASONIC ERROR";
    return;
  }

  if (distanceCM >= 25) {

    forward();
    robotStatus = "AUTO FORWARD";
    return;
  }

  stopMotors();
  robotStatus = "OBSTACLE - SCANNING";

  if (!safeWait(200)) return;

  float leftDistance = scanDirection(150);

  if (leftDistance < 0) {
    stopMotors();
    return;
  }

  float rightDistance = scanDirection(30);

  if (rightDistance < 0) {
    stopMotors();
    return;
  }

  servoAngle = 90;
  scanner.write(90);

  if (!safeWait(200)) return;

  if (leftDistance > 30 &&
      leftDistance > rightDistance) {

    robotStatus = "AUTO LEFT";
    turnLeft();

    safeWait(450);

  } else if (rightDistance > 30) {

    robotStatus = "AUTO RIGHT";
    turnRight();

    safeWait(450);

  } else {

    robotStatus = "AUTO BACKWARD";
    backward();

    if (!safeWait(500)) return;

    robotStatus = "AUTO TURN";
    turnRight();

    safeWait(600);
  }

  stopMotors();
}

// ======================================
// MAIN LOOP
// ======================================

void loop() {

  server.handleClient();

  // Read sensors periodically
  if (millis() - lastSensorRead >= 100) {

    lastSensorRead = millis();

    readGasSensors();
    distanceCM = getDistance();
  }

  // GAS ALERT HAS HIGHEST PRIORITY
  if (gasAlarm) {

    stopMotors();
    robotStatus = "GAS ALERT";

    server.handleClient();

    delay(30);
    return;
  }

  // ROBOT OFF
  if (!robotEnabled) {

    stopMotors();
    robotStatus = "ROBOT OFF";

    server.handleClient();

    delay(30);
    return;
  }

  // MANUAL CONTROL
  if (robotMode == "MANUAL") {

    // Motor direction is controlled by phone
    server.handleClient();

    delay(20);
    return;
  }

  // AUTOMATIC CONTROL
  if (robotMode == "AUTO") {

    automaticMode();
  }

  server.handleClient();

  delay(30);
}
