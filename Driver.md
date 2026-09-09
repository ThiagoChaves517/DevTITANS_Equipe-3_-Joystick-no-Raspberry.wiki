
Página de referência do **Time do Driver**. Documenta as decisões de arquitetura, o funcionamento do módulo de kernel e o passo a passo de build/teste.

## Decisões da equipe

| Decisão | Escolha | Justificativa |
|---|---|---|
| Conectividade | Cabo (USB) | Latência mínima, reconhecimento mais simples, menor risco de cronograma frente a Bluetooth |
| Implementação do driver | módulo de kernel USB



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
