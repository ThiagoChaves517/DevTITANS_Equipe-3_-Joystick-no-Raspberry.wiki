# Wiki — Controle SNES Bluetooth

## 1. Visão geral

O projeto implementa um **controle SNES sem fio**, utilizando um **ESP32-WROOM-32** como controlador físico e um dispositivo **Android/AOSP/GloDroid** como receptor.

O ESP32 lê os botões físicos, representa o estado no formato de 16 bits utilizado pelo protocolo SNES e transmite esse estado através de **Bluetooth Low Energy (BLE)**.

No Android, a aplicação recebe os estados BLE e os encaminha para um processo `snes_uinput_daemon`, que utiliza o mecanismo `uinput` do Linux para criar um dispositivo de entrada virtual.

### Arquitetura

```text
┌──────────────────────┐
│    ESP32-WROOM-32    │
│                      │
│  Botões físicos      │
│        ↓             │
│  ButtonInput         │
│        ↓             │
│  InputManager        │
│        ↓             │
│  SnesEngine          │
│        ↓             │
│  BleService          │
└──────────┬───────────┘
           │
           │ BLE
           ▼
┌──────────────────────┐
│       Android        │
│                      │
│   MainActivity       │
│        ↓             │
│ SnesDaemonClient     │
└──────────┬───────────┘
           │
           │ Unix Domain Socket
           ▼
┌──────────────────────┐
│ snes_uinput_daemon   │
│                      │
│      /dev/uinput     │
└──────────┬───────────┘
           │
           ▼
    /dev/input/event2
           │
           ▼
    Android Input System
```

---

# 2. Componentes do sistema

| Componente | Responsabilidade |
|---|---|
| ESP32-WROOM-32 | Controlador físico e transmissor BLE |
| `BoardConfig` | Configuração dos GPIOs |
| `ButtonInput` | Leitura dos botões |
| `InputManager` | Montagem do estado SNES |
| `SnesState` | Definição do protocolo de bits |
| `SnesEngine` | Geração do protocolo SNES |
| `BleService` | Comunicação BLE no ESP32 |
| `MainActivity` | Cliente BLE no Android |
| `SnesDaemonClient` | Comunicação com o daemon |
| `snes_uinput_daemon` | Conversão do estado em eventos Linux |
| `uinput` | Interface para criação do dispositivo virtual |
| `/dev/input/event2` | Dispositivo de entrada virtual |

---

# 3. ESP32

## 3.1 Hardware

O controlador utiliza:

**ESP32-WROOM-32**

O ESP32 possui duas responsabilidades:

1. Ler os botões físicos.
2. Transmitir o estado do controle através de BLE.

## 3.2 GPIOs dos botões

| Botão | GPIO |
|---|---:|
| B | 4 |
| Y | 5 |
| SELECT | 16 |
| START | 17 |
| A | 18 |
| X | 19 |

Os botões utilizam `INPUT_PULLUP`.

```text
HIGH → botão solto
LOW  → botão pressionado
```

---

# 4. Estado SNES

O estado do controle é representado por um inteiro de **16 bits**.

A lógica é **active-low**:

```text
0 → pressionado
1 → solto
```

## Mapeamento

| Bit | Botão |
|---:|---|
| 0 | B |
| 1 | Y |
| 2 | SELECT |
| 3 | START |
| 4 | UP |
| 5 | DOWN |
| 6 | LEFT |
| 7 | RIGHT |
| 8 | A |
| 9 | X |
| 10 | L |
| 11 | R |
| 12–15 | Reservados |

Estado sem nenhum botão pressionado:

```text
0xFFFF
```

A implementação física atual possui:

- B
- Y
- SELECT
- START
- A
- X

---

# 5. Arquitetura de software do ESP32

A implementação foi organizada em:

```text
BoardConfig
     │
     ▼
ButtonInput
     │
     ▼
InputManager
     │
     ├──────────────► BleService
     │
     ▼
SnesEngine
```

### `BoardConfig`

Centraliza os GPIOs da placa.

### `ButtonInput`

Responsável pela leitura elétrica dos botões.

### `InputManager`

Converte as entradas físicas em um estado SNES de 16 bits.

### `SnesState`

Define a representação dos bits e o estado `ALL_RELEASED`.

### `SnesEngine`

Gera o protocolo SNES.

### `BleService`

Transmite o estado do controle através de BLE.

---

# 6. SnesEngine

O `SnesEngine` gera os sinais necessários para o protocolo SNES.

| Sinal | GPIO |
|---|---:|
| LATCH | 27 |
| CLOCK | 14 |
| DATA | 12 |

## Temporização

Parâmetros utilizados:

```text
LATCH ≈ 12 µs
CLOCK HIGH ≈ 6 µs
CLOCK LOW ≈ 6 µs
```

Na validação com osciloscópio:

```text
CLOCK HIGH ≈ 7,2 µs
CLOCK LOW  ≈ 7,0 µs
Período     ≈ 14,2 µs
```

O protocolo SNES foi validado funcionalmente.

---

# 7. Bluetooth Low Energy

O ESP32 funciona como servidor BLE.

## Identificação

### Device Name

```text
SNES-BT-Controller
```

### Service UUID

```text
8b7e0001-5a9d-4c31-9f20-7d6a8e42b101
```

### State Characteristic

```text
8b7e0002-5a9d-4c31-9f20-7d6a8e42b101
```

## Característica

Propriedades:

```text
READ
NOTIFY
```

O estado SNES é transmitido utilizando **2 bytes little-endian**.

Exemplo:

```text
Estado:
0xFEFF

BLE:
FF FE
```

---

# 8. Android Receiver

O aplicativo Android possui:

```text
applicationId:
com.snesbt.receiver
```

A `MainActivity` é responsável pela comunicação BLE.

Fluxo:

```text
BLE Notification
      ↓
onCharacteristicChanged()
      ↓
handleState()
      ↓
SnesDaemonClient
```

O estado recebido é reconstruído a partir dos dois bytes recebidos.

---

# 9. Por que existe um daemon?

O aplicativo Android não possui acesso direto ao:

```text
/dev/uinput
```

Por isso, o APK não cria diretamente o dispositivo de entrada virtual.

A arquitetura utiliza:

```text
MainActivity
     ↓
Unix Socket
     ↓
snes_uinput_daemon
     ↓
/dev/uinput
```

O daemon é um processo **userspace** separado do aplicativo.

Sua responsabilidade é fazer a ponte entre o estado recebido pelo Android e o subsistema de entrada Linux.

> O daemon não é um driver de kernel. O projeto utiliza o mecanismo `uinput` e o subsistema de entrada existentes no Linux.

---

# 10. SnesDaemonClient

O `SnesDaemonClient` é o componente Android responsável pela comunicação com o daemon.

Socket utilizado:

```text
/data/local/tmp/snes_uinput.sock
```

Cada estado enviado possui exatamente:

```text
2 bytes
```

em formato:

```text
little-endian
```

Exemplo:

```text
0xFEF5

F5 FE
```

---

# 11. Unix Domain Socket

A comunicação entre o APK e o daemon ocorre através de:

```text
/data/local/tmp/snes_uinput.sock
```

Fluxo:

```text
Android APK
     │
     │ 2 bytes
     ▼
Unix Domain Socket
     │
     ▼
snes_uinput_daemon
```

---

# 12. snes_uinput_daemon

O daemon recebe estados de 16 bits.

Exemplo:

```text
0xFEFF
```

Ele compara:

```text
estado atual
     vs.
estado anterior
```

Quando detecta uma mudança, gera os eventos Linux correspondentes.

Exemplo:

```text
0xFFFF
   ↓
0xFEFF
```

O daemon identifica:

```text
A = pressionado
```

e gera:

```text
EV_KEY
BTN_A
1
```

Ao liberar:

```text
0xFEFF
   ↓
0xFFFF
```

gera:

```text
EV_KEY
BTN_A
0
```

Depois é enviado:

```text
EV_SYN
SYN_REPORT
```

---

# 13. Dispositivo virtual

O daemon cria um dispositivo virtual chamado:

```text
SNES-BT-Controller
```

## Botões

```text
BTN_A
BTN_B
BTN_X
BTN_Y
BTN_TL
BTN_TR
BTN_SELECT
BTN_START
```

## D-pad

```text
ABS_HAT0X
ABS_HAT0Y
```

O dispositivo foi identificado como:

```text
/dev/input/event2
```

---

# 14. D-pad

O D-pad utiliza dois eixos.

## Horizontal

```text
-1 → LEFT
 0 → neutro
+1 → RIGHT
```

## Vertical

```text
-1 → UP
 0 → neutro
+1 → DOWN
```

---

# 15. Fluxo completo de dados

Quando o usuário pressiona um botão:

```text
Botão físico
     ↓
ButtonInput
     ↓
InputManager
     ↓
estado SNES
     ↓
BleService
     ↓
BLE
     ↓
Android Bluetooth
     ↓
MainActivity
     ↓
handleState()
     ↓
SnesDaemonClient
     ↓
Unix Socket
     ↓
snes_uinput_daemon
     ↓
/dev/uinput
     ↓
Input Subsystem
     ↓
/dev/input/event2
     ↓
Android Input
```

---

# 16. Validação

## 16.1 ESP32 → SNES

O protocolo SNES foi testado e o timing foi medido com osciloscópio.

## 16.2 ESP32 → BLE → Android

Foi validado o recebimento de múltiplos estados e combinações de botões.

Exemplos observados:

```text
0xFFF7
0xFEF7
0xFEF5
0xFCF5
```

## 16.3 Socket → daemon

Foi utilizado um cliente de teste para enviar:

```text
0xFEFF
0xFFFE
0xFEF5
0xFCF5
0xFFFF
```

O daemon recebeu todos os estados.

## 16.4 uinput

O daemon criou:

```text
SNES-BT-Controller
```

e o sistema registrou:

```text
/dev/input/event2
```

## 16.5 getevent

O `getevent` confirmou eventos de entrada como:

```text
EV_KEY
BTN_A
```

e os respectivos eventos de liberação.

Isso confirmou:

```text
estado SNES
    ↓
daemon
    ↓
uinput
    ↓
Linux input event
```

---

# 17. Componentes descartados

Os seguintes componentes **não fazem parte da versão final**:

- Acesso direto do APK ao `/dev/uinput`;
- JNI para criação do `uinput` dentro do APK;
- RMT/GPTimer para geração do timing SNES;
- CRC/sequence do protocolo BLE;
- `snes_test_client`, utilizado somente para validação.

---

# 18. Estado atual do projeto

A arquitetura de comunicação está validada:

```text
ESP32
 ↓
BLE
 ↓
Android
 ↓
Unix Socket
 ↓
Daemon
 ↓
uinput
 ↓
/dev/input/event2
```

Durante o último teste foram observados repetidamente:

```text
0xFEF6
0xFEF4
0xFEF6
0xFEF4
...
```

Essa ocorrência indica uma questão ainda em investigação na leitura/estado dos botões do ESP32.

A arquitetura de comunicação permanece validada.

---

# 19. Referência rápida

## ESP32

```text
B       → GPIO 4
Y       → GPIO 5
SELECT  → GPIO 16
START   → GPIO 17
A       → GPIO 18
X       → GPIO 19
```

## SNES

```text
LATCH → GPIO 27
CLOCK → GPIO 14
DATA  → GPIO 12
```

## BLE

```text
Device:
SNES-BT-Controller

Service:
8b7e0001-5a9d-4c31-9f20-7d6a8e42b101

State:
8b7e0002-5a9d-4c31-9f20-7d6a8e42b101
```

## Android

```text
Package:
com.snesbt.receiver
```

## IPC

```text
/data/local/tmp/snes_uinput.sock
```

## Input

```text
Virtual device:
SNES-BT-Controller

Device:
/dev/input/event2
```

---

# 20. Conceito de driver

Nesta implementação **não existe um driver de kernel desenvolvido especificamente para o controle**.

A solução utiliza:

```text
Linux Input Subsystem
        +
      uinput
```

O `snes_uinput_daemon` é um processo **userspace** que alimenta esse subsistema.

Portanto, tecnicamente, a implementação pode ser descrita como:

> **Um bridge/daemon de entrada em userspace que converte o protocolo de estado do controle SNES recebido via BLE em eventos de entrada Linux através do mecanismo `uinput`.**
