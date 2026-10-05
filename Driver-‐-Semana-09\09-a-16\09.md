<html><head></head><body><h1>Teste do Driver via uinput (gamepad virtual)</h1>
<p><strong>Time:</strong> Driver
<strong>Status:</strong> Validado
<strong>Objetivo:</strong> Confirmar que o Android reconhece um gamepad criado por software, antes de o hardware do joystick (ESP32) estar pronto.</p>
<hr>
<h2>Introdução</h2>
<p>O driver do joystick tem duas partes: ler o protocolo do SNES (LATCH/CLOCK/DATA vindos do ESP32) e entregar isso ao Android como eventos de um controle. Testando as duas partes juntas, qualquer erro na parte do Android só apareceria com o hardware montado.</p>
<p>Para separar o problema, criamos um dispositivo de entrada falso usando o recurso <strong>uinput</strong> do Linux, que permite a um programa comum pedir ao kernel para criar um <code>/dev/input/eventX</code> e ele mesmo gerar os eventos. Para o Android, esse dispositivo é indistinguível de um controle real.</p>
<p>Esse teste comprova que, quando o driver de verdade decodificar o protocolo SNES, a parte de "entregar isso ao Android" já está resolvida.</p>
<hr>
<h2>Pré-requisitos</h2>
<ul>
<li>Raspberry Pi 4 com AOSP rodando (Android 14, kernel <code>6.6.58-android15-0-GloDroid</code>)</li>
<li>Acesso via ADB (USB-C ou rede) com <code>adb devices</code> mostrando o aparelho como <code>device</code></li>
<li><code>adb root</code> funcionando (build <code>userdebug</code>/<code>eng</code>)</li>
<li>Kernel com <code>CONFIG_INPUT_UINPUT=y</code> (confirmado via <code>/proc/config.gz</code>)</li>
<li>Homebrew instalado no Mac/Linux usado para compilar</li>
</ul>
<hr>
<h2>Passo 1 — Instalar o NDK (compilador para Android)</h2>
<pre><code class="language-bash">brew install --cask android-ndk
</code></pre>
<p>Localizar o compilador para ARM64:</p>
<pre><code class="language-bash">export NDK_BIN=$(brew --prefix)/share/android-ndk/toolchains/llvm/prebuilt/darwin-x86_64/bin
ls $NDK_BIN | grep aarch64-linux-android34
</code></pre>
<p>Deve aparecer <code>aarch64-linux-android34-clang</code>. Esse é o compilador que gera binários ARM64 para o Android a partir do Mac/Linux (compilação cruzada).</p>
<hr>
<h2>Passo 2 — Criar o arquivo <code>snes_uinput.c</code></h2>
<pre><code class="language-bash">mkdir -p ~/joystick &amp;&amp; cd ~/joystick
nano snes_uinput.c
</code></pre>
<p>Conteúdo do arquivo:</p>
<pre><code class="language-c">#include &lt;linux/uinput.h&gt;
#include &lt;fcntl.h&gt;
#include &lt;string.h&gt;
#include &lt;unistd.h&gt;
#include &lt;sys/ioctl.h&gt;
#include &lt;stdio.h&gt;

static void emit(int fd, int type, int code, int val) {
    struct input_event ev = {0};
    ev.type = type; ev.code = code; ev.value = val;
    write(fd, &amp;ev, sizeof ev);
}

int main(void) {
    int fd = open("/dev/uinput", O_WRONLY | O_NONBLOCK);
    if (fd &lt; 0) { perror("open /dev/uinput"); return 1; }

    ioctl(fd, UI_SET_EVBIT, EV_KEY);
    int btns[] = {BTN_A, BTN_B, BTN_X, BTN_Y, BTN_TL, BTN_TR, BTN_SELECT, BTN_START};
    for (int i = 0; i &lt; 8; i++) ioctl(fd, UI_SET_KEYBIT, btns[i]);

    ioctl(fd, UI_SET_EVBIT, EV_ABS);
    int axes[] = {ABS_HAT0X, ABS_HAT0Y};
    for (int i = 0; i &lt; 2; i++) {
        ioctl(fd, UI_SET_ABSBIT, axes[i]);
        struct uinput_abs_setup as = {0};
        as.code = axes[i]; as.absinfo.minimum = -1; as.absinfo.maximum = 1;
        ioctl(fd, UI_ABS_SETUP, &amp;as);
    }

    struct uinput_setup us = {0};
    us.id.bustype = BUS_VIRTUAL; us.id.vendor = 0x1234; us.id.product = 0x0001;
    strcpy(us.name, "SNES Joystick");
    ioctl(fd, UI_DEV_SETUP, &amp;us);
    ioctl(fd, UI_DEV_CREATE);

    for (;;) {                       // teste: aperta e solta o botao A a cada segundo
        emit(fd, EV_KEY, BTN_A, 1); emit(fd, EV_SYN, SYN_REPORT, 0); sleep(1);
        emit(fd, EV_KEY, BTN_A, 0); emit(fd, EV_SYN, SYN_REPORT, 0); sleep(1);
    }
}
</code></pre>
<p><strong>O que cada parte faz:</strong></p>

Trecho | Função
-- | --
open("/dev/uinput") | Abre a interface do kernel para criar dispositivos de entrada
UI_SET_EVBIT / UI_SET_KEYBIT | Declara os tipos de evento (EV_KEY) e os botões suportados (A, B, X, Y, L, R, Select, Start)
UI_SET_ABSBIT / UI_ABS_SETUP | Declara os eixos do D-pad (ABS_HAT0X/Y), faixa de -1 a 1
UI_DEV_SETUP / UI_DEV_CREATE | Dá nome e identificação ao dispositivo e manda o kernel criá-lo de fato
emit(...) + SYN_REPORT | Envia um evento de botão; o SYN_REPORT marca o fim de um "pacote" de eventos


<hr>
<h2>Passo 3 — Compilar</h2>
<pre><code class="language-bash">$NDK_BIN/aarch64-linux-android34-clang snes_uinput.c -o snes_uinput
file snes_uinput
</code></pre>
<p>Saída esperada:</p>
<pre><code>snes_uinput: ELF 64-bit LSB pie executable, ARM aarch64, ... interpreter /system/bin/linker64
</code></pre>
<p>Isso confirma que o binário foi gerado para ARM64/Android, e não para o computador usado na compilação.</p>
<hr>
<h2>Passo 4 — Enviar para o Raspberry</h2>
<pre><code class="language-bash">adb root
adb push snes_uinput /data/local/tmp/
adb shell chmod +x /data/local/tmp/snes_uinput
</code></pre>
<p>O <code>adb root</code> é necessário porque <code>/dev/uinput</code> não é acessível pelo usuário <code>shell</code> padrão. <code>/data/local/tmp</code> é a pasta em que o ADB pode gravar e executar arquivos.</p>
<hr>
<h2>Passo 5 — Rodar e verificar</h2>
<p><strong>Terminal 1</strong> (deixar rodando):</p>
<pre><code class="language-bash">adb shell /data/local/tmp/snes_uinput
</code></pre>
<p><strong>Terminal 2</strong> — camada do kernel:</p>
<pre><code class="language-bash">adb shell getevent -lp    # lista o dispositivo criado e suas capacidades
adb shell getevent -l     # mostra os eventos em tempo real
</code></pre>
<p><strong>Terminal 2</strong> — camada do Android:</p>
<pre><code class="language-bash">adb shell dumpsys input | grep -A12 "SNES Joystick"
</code></pre>
<p>Para encerrar: <code>Ctrl+C</code> no Terminal 1. O dispositivo desaparece automaticamente quando o processo termina.</p>
<hr>
<h2>Resultado obtido</h2>
<ul>
<li><code>getevent -lp</code> listou <code>add device 3: /dev/input/event2</code> com <code>name: "SNES Joystick"</code>.</li>
<li><code>getevent -l</code> mostrou o botão alternando <code>DOWN</code>/<code>UP</code> a cada segundo (aparece como <code>BTN_GAMEPAD</code>, que é o mesmo código de <code>BTN_A</code> — o <code>getevent</code> só exibe um dos nomes possíveis para aquele código).</li>
<li><code>dumpsys input</code> confirmou:
<pre><code>Classes: KEYBOARD | GAMEPAD | JOYSTICK | LIGHT
</code></pre>ou seja, o Android reconheceu o dispositivo como um gamepad de verdade, com <code>KeyLayoutFile: /system/usr/keylayout/Generic.kl</code>.</li>
</ul>
<p><strong>Conclusão:</strong> a cadeia "criar dispositivo → kernel expõe <code>/dev/input/eventX</code> → Android reconhece como gamepad" está validada e funcionando.</p>
<hr>
<h2>O que ainda falta</h2>
<ul>
<li>[ ] Ler os pinos GPIO (LATCH, CLOCK, DATA) vindos do ESP32</li>
<li>[ ] Decodificar o frame de 16 bits do protocolo SNES</li>
<li>[ ] Substituir o loop de teste por eventos reais (só enviar quando o estado do botão mudar)</li>
<li>[ ] Testar os eixos do D-pad (<code>ABS_HAT0X/Y</code>), só o botão A foi testado até agora</li>
<li>[ ] Avaliar se essa lógica será portada para um módulo de kernel (<code>.ko</code>), conforme decisão da equipe, ou mantida em userspace</li>
</ul>
<hr>
<h2>Observações técnicas</h2>
<ul>
<li>Essa é uma implementação em <strong>userspace</strong> (um processo comum, não um módulo de kernel). Serve para validar a lógica rapidamente, sem precisar recompilar o kernel do AOSP.</li>
<li>A API usada aqui (<code>uinput</code>) tem uma equivalente em kernel-space (<code>input_allocate_device</code>, <code>input_report_key</code>, <code>input_sync</code>), então a lógica de decodificação do protocolo SNES escrita agora poderá ser reaproveitada se/quando a equipe migrar para o módulo <code>.ko</code>.</li>
<li>O kernel do build (<code>6.6.58-android15-0-GloDroid</code>) tem <code>CONFIG_MODVERSIONS=y</code>, o que significa que um módulo <code>.ko</code> precisaria ser compilado contra a árvore exata desse kernel — por isso a validação por uinput foi priorizada primeiro.</li>
</ul></body></html>