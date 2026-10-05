# Compilação e Deploy

Este procedimento é usado quando o projeto já está configurado e funcionando.  
Ele contém somente os comandos necessários para:

1. Compilar o APK Android.
2. Compilar o daemon `snes_uinput_daemon`.
3. Enviar os arquivos para a placa.
4. Iniciar o daemon.
5. Iniciar o aplicativo Android e visualizar os logs.

---

## 1. Terminal 1 — Compilar e enviar

Na raiz do projeto Android:

```bash
cd /caminho/do/projeto
```

### 1.1 Compilar o APK

```bash
./gradlew assembleDebug
```

O APK será gerado em:

```text
app/build/outputs/apk/debug/app-debug.apk
```

### 1.2 Configurar o NDK

```bash
export NDK="$HOME/Library/Android/sdk/ndk/27.0.12077973"
```

### 1.3 Compilar o daemon

```bash
"$NDK/toolchains/llvm/prebuilt/darwin-x86_64/bin/aarch64-linux-android35-clang" \
    -O2 -Wall -Wextra \
    app/src/main/native/snes_uinput_daemon.c \
    -o app/src/main/native/snes_uinput_daemon
```

### 1.4 Instalar o APK na placa

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 1.5 Enviar o daemon para a placa

```bash
adb push app/src/main/native/snes_uinput_daemon /data/local/tmp/
```

### 1.6 Dar permissão de execução

```bash
adb shell chmod 755 /data/local/tmp/snes_uinput_daemon
```

---

## 2. Terminal 2 — Iniciar o daemon

Abra um segundo terminal e execute:

```bash
adb shell /data/local/tmp/snes_uinput_daemon
```

Deixe este terminal aberto enquanto o sistema estiver sendo utilizado.

O daemon será responsável por receber os estados enviados pelo aplicativo e gerar os eventos através do `/dev/uinput`.

---

## 3. Terminal 3 — Iniciar o aplicativo

Abra um terceiro terminal.

Inicie o aplicativo:

```bash
adb shell am start -n com.snesbt.receiver/.MainActivity
```

Depois acompanhe os logs:

```bash
adb logcat -s SnesBtReceiver SnesDaemonClient
```

---

## 4. Fluxo final

O processo completo fica:

```text
                    COMPILAÇÃO
                       │
          ┌────────────┴────────────┐
          │                         │
       Gradle                    NDK/Clang
          │                         │
          ↓                         ↓
   app-debug.apk          snes_uinput_daemon
          │                         │
          │ adb install             │ adb push
          ↓                         ↓
      Android                  /data/local/tmp/
          │                         │
          │ BLE                     │
          ↓                         ↓
       ESP32 ───────────────→ APK → Daemon
                                      │
                                      ↓
                                 /dev/uinput
                                      │
                                      ↓
                              /dev/input/eventX
```

---

## Resumo dos comandos

### Terminal 1

```bash
cd /caminho/do/projeto

./gradlew assembleDebug

export NDK="$HOME/Library/Android/sdk/ndk/27.0.12077973"

"$NDK/toolchains/llvm/prebuilt/darwin-x86_64/bin/aarch64-linux-android35-clang" \
    -O2 -Wall -Wextra \
    app/src/main/native/snes_uinput_daemon.c \
    -o app/src/main/native/snes_uinput_daemon

adb install -r app/build/outputs/apk/debug/app-debug.apk

adb push app/src/main/native/snes_uinput_daemon /data/local/tmp/

adb shell chmod 755 /data/local/tmp/snes_uinput_daemon
```

### Terminal 2

```bash
adb shell /data/local/tmp/snes_uinput_daemon
```

### Terminal 3

```bash
adb shell am start -n com.snesbt.receiver/.MainActivity

adb logcat -s SnesBtReceiver SnesDaemonClient
```
