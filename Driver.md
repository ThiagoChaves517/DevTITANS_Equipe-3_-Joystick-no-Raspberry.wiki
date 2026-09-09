<html><head></head><body><h1>Driver do Joystick — Equipe 03</h1>
<p>Página de referência do <strong>Time do Driver</strong> (Raphael, William, Caio). Documenta as decisões de arquitetura, o funcionamento do módulo de kernel e o passo a passo de build/teste.</p>
<h2>Decisões da equipe</h2>

Decisão | Escolha | Justificativa
-- | -- | --
Conectividade | Cabo (USB) | Latência mínima, reconhecimento mais simples, menor risco de cronograma frente a Bluetooth
Implementação do driver | Escrito do zero (módulo de kernel USB próprio) | Não depende do hid-generic; segue o mesmo padrão de drivers de gamepad "puros" já existentes no kernel Linux (ex: xpad.c)


<p>O código-fonte do esqueleto está em <a href="https://claude.ai/blob/main/snes_joystick_driver.c"><code>snes_joystick_driver.c</code></a> no repositório, junto com o <a href="https://claude.ai/blob/main/Makefile"><code>Makefile</code></a> para compilação.</p>
<h2>Pendências</h2>
<ul>
<li>[ ] Vendor ID / Product ID reais do dispositivo (definidos pelo Time do Firmware)</li>
<li>[ ] Layout exato do relatório USB (quais bytes/bits correspondem a cada botão e a cada eixo do acelerômetro)</li>
<li>[ ] Estratégia para evitar conflito com o <code>hid-generic</code> — firmware anunciar classe USB vendor-specific, ou entrada de quirk (<code>HID_QUIRK_IGNORE</code>) no <code>hid-core</code> do kernel do AOSP</li>
<li>[ ] Toolchain de cross-compilação definido com o Time do Raspberry (<code>ARCH</code>, <code>CROSS_COMPILE</code>) e forma de carregamento do módulo (built-in vs <code>insmod</code> no boot)</li>
</ul>
<h2>Como compilar e testar</h2>
<pre><code class="language-bash">make                      # compila o módulo (.ko)
sudo insmod snes_joystick_driver.ko
dmesg | tail              # confere se o probe() rodou sem erro
evtest                    # deve listar "SNES Joystick com Acelerometro"
sudo rmmod snes_joystick_driver
</code></pre>
<p>Para cross-compilar para o kernel do AOSP (Raspberry Pi):</p>
<pre><code class="language-bash">make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- KDIR=/caminho/para/kernel/da/raspberry
</code></pre>
<p>Ferramentas de validação úteis:</p>
<ul>
<li><code>cat /proc/bus/input/devices</code> — confirma se o dispositivo foi reconhecido e quais capacidades (<code>EV_KEY</code>, <code>EV_ABS</code>) ele anuncia</li>
<li><code>evtest</code> — mostra os eventos de botão/eixo em tempo real</li>
<li><code>adb shell getevent -lt /dev/input/eventX</code> — mesma validação, já rodando o AOSP</li>
</ul>
<h2>Referências consultadas</h2>
<ul>
<li><strong><code>gamecon.c</code></strong> — driver oficial do kernel Linux mainline para controles NES/SNES/N64/PSX via porta paralela; base conceitual para o bit-banging do protocolo SNES.</li>
<li><strong><code>gamecon_gpio_rpi</code></strong> (marqs) — adaptação do <code>gamecon.c</code> para GPIO do Raspberry Pi, em espaço de kernel.</li>
<li><strong><code>SNESDev-RPi</code></strong> — alternativa em user-space, expõe controles SNES como HID gamepad.</li>
<li><strong><code>snes-controller-driver-using-raspberry-pi-gpio</code></strong> (sea212) — driver de kernel moderno para SNES via GPIO.</li>
<li><strong><code>xpad.c</code></strong> — driver USB "puro" para controles de Xbox no kernel mainline; modelo de referência para a estrutura do nosso driver (USB direto, sem passar pelo <code>hid-generic</code>).</li>
</ul>
<h2>Progresso semanal</h2>
<blockquote>
<p>Preencher a cada semana com o que foi feito por cada integrante do Time do Driver. Não precisa registrar tudo — só o suficiente para montar a apresentação de progresso depois.</p>
</blockquote>
<h3>Semana de DD/MM</h3>
<ul>
<li><strong>Raphael:</strong></li>
<li><strong>William:</strong></li>
<li><strong>Caio:</strong></li>
</ul></body></html># Driver do Joystick — Equipe 03

Página de referência do **Time do Driver** (Raphael, William, Caio). Documenta as decisões de arquitetura, o funcionamento do módulo de kernel e o passo a passo de build/teste.

## Decisões da equipe

| Decisão | Escolha | Justificativa |
|---|---|---|
| Conectividade | Cabo (USB) | Latência mínima, reconhecimento mais simples, menor risco de cronograma frente a Bluetooth |
| Implementação do driver | módulo de kernel USB

## Arquitetura

```mermaid
flowchart TD
    A["Joystick com acelerômetro<br/>(protocolo SNES)"] --> B["Firmware do microcontrolador<br/>(empacota botões + acelerômetro via USB)"]
    B --> C["snes_joystick_driver.ko"]
    C --> D["Subsistema de Input do Linux"]
    D --> E["AOSP]
    E --> F["App de controle do braço robótico"]
```

O driver é um `usb_driver` registrado no kernel, com quatro partes principais:

| Parte | Responsabilidade |
|---|---|
| `usb_device_id` | Identifica o dispositivo pelo Vendor ID / Product ID definidos pelo Time do Firmware |
| `probe()` | Cria o `input_dev`, declara botões (`EV_KEY`) e eixos do acelerômetro (`EV_ABS`), e prepara a URB de interrupção USB |
| Callback de IRQ da URB | Executado a cada pacote recebido via USB; faz o parsing dos bytes crus e chama `input_report_key()` / `input_report_abs()` / `input_sync()` |
| `disconnect()` | Libera os recursos quando o cabo é removido |

## Pendências

- [ ] Vendor ID / Product ID reais do dispositivo (definidos pelo Time do Firmware)
- [ ] Layout exato do relatório USB (quais bytes/bits correspondem a cada botão e a cada eixo do acelerômetro)
- [ ] Estratégia para evitar conflito com o `hid-generic` — firmware anunciar classe USB vendor-specific, ou entrada de quirk (`HID_QUIRK_IGNORE`) no `hid-core` do kernel do AOSP
- [ ] Toolchain de cross-compilação definido com o Time do Raspberry (`ARCH`, `CROSS_COMPILE`) e forma de carregamento do módulo (built-in vs `insmod` no boot)


### Responsável
- **Raphael:**
