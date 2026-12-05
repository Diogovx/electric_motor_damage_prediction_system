# Diagnóstico de falhas em motores elétricos com TinyML no ESP32-S3
 
Firmware do nó de borda do TCC *Diagnóstico de falhas em motores elétricos com TinyML no ESP32-S3, reconfigurável por MQTT* (Engenharia da Computação, IBMR, 2026).
 
O ESP32-S3 lê vibração (ADXL345) e corrente (INA219), calcula as características espectrais, classifica a condição do motor com uma rede neural int8 (TensorFlow Lite for Microcontrollers) e publica o resultado. O **modelo, os sensores e os parâmetros de processamento são trocados em campo por MQTT, sem recompilar o firmware**.
 
> **Escopo.** Trocar o modelo e escolher entre os sensores já suportados (ADXL345 e INA219) é feito só por configuração. Um tipo de sensor novo ainda exige escrever um adaptador e recompilar.
 
## Como funciona
 
```
Node-RED ──MQTT──▶ ESP32-S3 (nó de borda) ◀──I²C── ADXL345 + INA219
   │                 │  aquisição (núcleo 1) → DSP espectral → inferência (núcleo 0)
   │                 └─ LittleFS: config.json + modelo .tflite
   └─ publica a reconfiguração (QoS 1) e recebe o status
 
ESP32 secundário (nó de atuação) ──PWM──▶ motor N20 ou JGB37-520
```
 
- **Aquisição:** 100 Hz por *polling*, janela de 256 amostras (2,56 s), passo de 12 amostras (120 ms). O período de amostragem precisa ser múltiplo de 10 ms (tick do FreeRTOS em 100 Hz). Se uma leitura falha, o sensor devolve NaN, o controlador repete a última leitura válida e conta a falha.
- **Características:** 13 por canal (análise espectral do Edge Impulse, FFT 16). Com os 4 canais (ax, ay, az, corrente) são 52 entradas.
- **Modelo:** MLP int8 52-20-10-3, três classes: Saudável, Subtensão e Falha de engrenagem.
- **Reconfiguração:** a mensagem passa por validação (tamanho, formato e CRC32), é gravada no LittleFS, o novo sensor e o novo modelo são inicializados e um autoteste com sinal sintético confirma o funcionamento. Se algo falha, o sistema volta sozinho à versão anterior (rollback).
 
### Arquitetura de software (C++)
 
| Classe | Papel |
|---|---|
| `ISensor` | Interface única dos sensores (`init`, `readData`, `getSamplingRate`) |
| `ADXL345Adapter`, `INA219Adapter` | Adaptadores concretos (padrão Hardware Adapter) |
| `SensorFactory` | Cria o sensor indicado na configuração, a partir de uma tabela de registro (variação do Factory Method parametrizado) |
| `ModelManager` | Carrega o `.tflite` do LittleFS, ajusta a arena e executa a inferência |
| `SystemController` | Recebe a configuração por MQTT, coordena a troca e o rollback |
 
## Hardware
 
| Item | Detalhe |
|---|---|
| Placa | ESP32-S3-DevKitM-1 (módulo N16R8) |
| Vibração | ADXL345, I²C, endereço 0x53, ±16 g |
| Corrente | INA219, I²C, endereço 0x40, shunt 0,1 Ω |
| Barramento | I²C compartilhado, SDA GPIO 8, SCL GPIO 9, 100 kHz |
| Motores | N20 5 V (ponte TB6612FNG) e JGB37-520 12 V (ponte BTS7960) |
| Nó de atuação | ESP32 separado que gera as condições por PWM (repositório à parte) |
 
## Tópicos MQTT
 
| Tópico | Sentido | Uso |
|---|---|---|
| `tcc/motor/cmd/reconfig` | Node-RED → ESP32 | Comando de reconfiguração (QoS 1) |
| `tcc/motor/status` | ESP32 → Node-RED | Estado (`running`, `rollback`...), retido, com *last will* |
 
Limites validados no firmware (`src/system/runtime_config.h`): até 4 sensores, 8 canais, 8 classes e 256 características; arena entre 512 e 65536 B (o `ModelManager` recusa menos de 1024 B); mensagem MQTT de até 32 kB. O modelo viaja em base64 dentro do JSON, então na prática ele tem menos de 24 kB.
 
## Requisitos
 
- [PlatformIO](https://platformio.org/) com framework ESP-IDF (versão usada: 6.0.1)
- Broker MQTT (Mosquitto) e Node-RED na rede local, em 2,4 GHz
- O SDK do Edge Impulse (análise espectral) já está em `components/edge-impulse`. Os modelos não ficam embutidos no firmware: são enviados por MQTT ou gravados em `data/`
 
## Compilar e gravar
 
```bash
git clone <URL-DO-REPOSITORIO>
cd <PASTA-DO-PROJETO>
cp src/system/secrets.example.h src/system/secrets.h   # edite com a sua rede e o broker
pio run               # compila
pio run -t upload     # grava o firmware na placa (USB nativa, /dev/ttyACM0)
pio run -t uploadfs   # grava a pasta data/ (config.json e model.tflite) no LittleFS
pio device monitor    # monitor serial
```
 
**Rede Wi-Fi e broker:** `src/system/secrets.h` (ignorado pelo Git) traz só os valores **padrão**. As credenciais salvas na NVS têm prioridade e podem ser trocadas **sem recompilar** pelo portal de configuração. O portal abre sozinho quando não há rede configurada ou depois de 6 falhas seguidas de conexão: conecte-se à rede `TCC-Motor-Setup` criada pelo ESP32 (a senha está em `src/system/net_portal.cpp`), abra a página de configuração, informe SSID, senha e broker (`mqtt://IP:1883`) e salve. O dispositivo reinicia e conecta.
 
## Configuração
 
O arquivo `/storage/config.json` (no LittleFS da placa) define os sensores ativos, os parâmetros do processamento e o modelo. No repositório:
 
- `data/config.json` e `data/model.tflite` são os arquivos ativos gravados na placa por `uploadfs`. Em `data/` ficam também os payloads de teste `test_a.json` e `test_b.json`, usados pelo botão BOOT (veja "Reconfigurar por MQTT").
- `configs/` guarda modelos de configuração por motor: `jgb37.json`, `jgb37_v2.json` e `n20.json`. Eles **não trazem `model.size` nem `model.crc32`**: `tools/make_data.py` calcula esses dois campos a partir do `.tflite` e gera os arquivos de `data/`.
 
Exemplo (JGB37-520, quatro canais):
 
```json
{
  "version": 1,
  "motor": "jgb37-520",
  "sensors": [
    {"type": "ADXL345", "channels": 3, "range_g": 16},
    {"type": "INA219", "channels": 1}
  ],
  "window": {"sampling_hz": 100, "size_ms": 2560, "stride_ms": 128},
  "dsp": {
    "fft_length": 16, "peaks": 3, "peaks_threshold": 0.1,
    "power_edges": "0.1, 0.5, 1.0, 2.0, 5.0",
    "do_log": true, "fft_overlap": true,
    "filter_type": "none", "filter_cutoff": 3.0, "filter_order": 6,
    "scale_axes": 1.0, "decimation": 1
  },
  "model": {
    "arena_bytes": 8192, "features": 52,
    "labels": ["Falha de engrenagem", "Saudavel", "Subtensao"],
    "size": 3776, "crc32": "0x85d51a33"
  }
}
```
 
| Campo | Significado |
|---|---|
| `version` | Número da versão da configuração. Usado no status e no rollback |
| `motor` | Nome do motor a que o modelo se destina |
| `sensors[]` | Sensores ativos. `type` escolhe o adaptador (`ADXL345` ou `INA219`), `channels` é o número de canais (precisa ser igual ao do tipo: ADXL345 = 3, INA219 = 1, senão a configuração é rejeitada) e `range_g` é a faixa do ADXL345 em g (2, 4, 8 ou 16). **A ordem da lista é a ordem das colunas usadas no treino.** Retirar um sensor da lista o desativa, sem recompilar |
| `window.sampling_hz` | Taxa de amostragem. Aceita 100, 50, 25, 20 ou 10 Hz (período múltiplo de 10 ms). O trabalho usa 100 Hz |
| `window.size_ms` | Tamanho da janela (2560 ms = 256 amostras) |
| `window.stride_ms` | Passo entre janelas. Com 128 ms, a 100 Hz o passo é 12,8 amostras e o firmware usa 12 (**120 ms efetivos**), como o Edge Impulse Studio |
| `dsp.*` | Parâmetros da análise espectral do Edge Impulse (FFT, picos, bordas de potência, log, filtro, escala, decimação). Devem ser **idênticos aos usados no treino**. `filter_cutoff` e `filter_order` não têm efeito com `filter_type: "none"` |
| `model.arena_bytes` | Memória reservada para o TensorFlow Lite Micro (a validação aceita 512 B, mas o `ModelManager` recusa menos de 1024 B e a troca falha com rollback). O modelo do JGB37 usa 980 B |
| `model.features` | Número de entradas da rede: 13 por canal (4 canais = 52) |
| `model.labels` | Nomes das classes (de 2 a 8), **na mesma ordem das saídas do modelo**. O firmware não confere se `features` e `labels` batem com as entradas e saídas do modelo |
| `model.size`, `model.crc32` | Tamanho e CRC32 do `.tflite`, conferidos na validação antes de aplicar |
 
## Reconfigurar por MQTT
 
Cada reconfiguração é **uma única mensagem JSON** publicada em `tcc/motor/cmd/reconfig`:
 
```json
{"config": { ...o config.json... }, "model_b64": "<.tflite em base64>", "tag": "A", "trial": 1}
```
 
`tag` e `trial` são opcionais e só identificam o ensaio nos registros. `config.model.size` e `config.model.crc32` são **obrigatórios**: sem eles a mensagem é rejeitada.
 
Ordem no firmware (`SystemController::onMqttConfigReceived`): valida (tamanho, CRC32 e cabeçalho `TFL3` do modelo), grava em arquivos temporários, relê o modelo e confere o CRC, guarda a versão anterior (`.prev`), ativa os arquivos novos e aplica (`reconfigureRuntime`: para as tarefas, libera os sensores antigos, cria e inicia os novos, carrega o modelo, roda o autoteste e retoma). Se algo falhar, restaura a versão anterior.
 
1. Importe `nodered/flow_reconfig.json` no Node-RED. Os caminhos dos arquivos dentro do fluxo são absolutos (`/home/diogo/...`): ajuste para a sua máquina.
2. Gere os payloads com `python3 tools/make_data.py configA.json modeloA.tflite configB.json modeloB.tflite`, que cria `data/test_a.json` e `data/test_b.json`. O fluxo lê esses arquivos e publica.
3. Acompanhe `tcc/motor/status`: `online` e `offline` (conexão), `running` (aplicado), `rejected` (a validação falhou, com o motivo), `rollback` (falhou ao aplicar e voltou à versão anterior), `stopped` (falhou e não havia versão para voltar) e `summary` (tempos do ensaio).
 
Para testar sem MQTT, o botão **BOOT** da placa alterna entre `/storage/test_a.json` e `/storage/test_b.json`.
 
Os ensaios de troca ficam registrados em `logs/reconfig_trials*.csv` (os de 30 ensaios por combinação estão em `logs/reconfig_trials_30ensaios_*.csv`) e podem ser analisados com `tools/analyze_trials.py`.
 
## Adicionar um novo sensor
 
Trocar entre ADXL345 e INA219 é só configuração. Um tipo de sensor **novo** exige código e recompilação, mas o resto do firmware não muda: a aquisição, o processamento e a inferência só conhecem a interface `ISensor`.
 
1. **Escreva o adaptador.** Crie uma classe que implemente `ISensor` (`init`, `readData(float*)` e `getSamplingRate`). Toda a conversa com o barramento (registradores, endereço, calibração) fica dentro dela. Use `ADXL345Adapter` e `INA219Adapter` como modelo. Os adaptadores ficam em `src/sensors/`, e o acesso ao barramento em `src/drivers/`.
2. **Registre na fábrica.** Em `sensor_factory.cpp` (`src/sensors/`):
   - acrescente o novo valor ao enum `SensorType`;
   - escreva uma função que cria o adaptador, como `makeAdxl345()`;
   - adicione **uma linha** à tabela `REGISTRY`, o ponto de extensão, com o nome usado em `"type"` no `config.json`, o `SensorType`, o número de canais e a função criadora:
 
```cpp
ISensor* makeMeuSensor() { return new MeuSensorAdapter(); }
 
const Entry REGISTRY[] = {
    {"ADXL345",   SensorType::ADXL345,   3, makeAdxl345},
    {"INA219",    SensorType::INA219,    1, makeIna219},
    {"MEUSENSOR", SensorType::MEUSENSOR, 2, makeMeuSensor},
};
```
 
   A mesma tabela alimenta `createSensor`, `sensorTypeFromName` (converte o `"type"` do JSON; um nome que não está na tabela não é reconhecido) e `sensorChannels`. Por isso o nome no `config.json` precisa ser igual ao da tabela.
3. **Declare o sensor na configuração.** No `config.json`, inclua o sensor pelo tipo, com seus canais e parâmetros, como os outros (veja a seção "Configuração"). Por exemplo: `{"type": "MEUSENSOR", "channels": 2}` (o número de canais deve ser igual ao da tabela `REGISTRY`, senão a configuração é rejeitada), com os parâmetros que o seu adaptador precisar (o ADXL345 usa `range_g`). Some os canais ao `model.features` (13 por canal).
 
   **Parâmetros próprios do sensor:** se o seu sensor precisa de um parâmetro que `init()` não resolve (como a faixa do ADXL345), hoje ele é tratado em `reconfigureRuntime()`, em `src/system/system_controller.cpp`, que chama `setRange()` só quando o tipo é `ADXL345`. Um sensor com parâmetro próprio exige acrescentar um caso ali e o campo correspondente em `parseRuntimeConfig`. Um sensor sem parâmetros extras precisa só da linha na tabela.
4. **Gere um modelo para os novos canais.** A entrada da rede é o número de canais vezes 13 características. Com um canal a mais, são 13 entradas a mais, então o modelo antigo não serve: grave os dados com o sensor novo, treine no Edge Impulse (mantendo os parâmetros do DSP iguais aos da configuração) e exporte o `.tflite`. O firmware não confere se `model.features` e `model.labels` batem com as entradas e saídas do modelo, então essa conferência é sua.
5. **Compile, grave e envie.** Compile e grave o firmware uma vez. Depois, o novo `config.json` e o novo modelo são enviados por MQTT, como em qualquer reconfiguração.
 
Limites aceitos pela validação: até 4 sensores, 8 canais, 8 classes e 256 características. Passar disso exige alterar esses limites no código.
 
Para conferir se o adaptador funciona antes de treinar, envie uma configuração só com o novo sensor e veja se as leituras chegam à taxa esperada (100 amostras/s no firmware atual; o log `ACQ` mostra, a cada segundo, a taxa e as leituras inválidas). O autoteste da reconfiguração também usa um sinal sintético, e se algo falhar o sistema volta à versão anterior.
 
## Modelos
 
Os modelos foram treinados no Edge Impulse (projeto do JGB37-520: classes Falha de engrenagem, Saudável e Subtensão) e exportados como biblioteca C++ int8. Para um novo motor: grave o dataset, treine, exporte, converta e envie o novo `.tflite` com o `config.json` correspondente. Os dados de cada motor estão em `dataset/` (`jgb37` e `n20`), os modelos exportados em `models/` (um por motor e por combinação de sensores, como `jgb_adxl`, `jgb_ina`, `n20_adxl_only` e `n20_ina_only`) e `model/` guarda os `.tflite` usados nos testes. As capturas de tela do Edge Impulse (impulso, características espectrais e classificador) estão em `edge_impulse/`.
 
## Resultados
 
Condições emuladas por PWM em regime permanente (motor a 100% de PWM, primeiros 5 s descartados), com treino e teste separados por gravação.
 
| Teste | JGB37-520 | N20 |
|---|---|---|
| Embarcado, 4 canais, int8 | 99,8% (1371/1374) | 100% (1170/1170) |
| Edge Impulse, 1512 janelas (float32 / int8) | 99,87% / 99,80% | — |
| Só INA219 | 99,3% | 100% |
| Só ADXL345 | 67,8% | 41,3% |
| Modelo de um motor usado no outro | 34,6% | 41,2% |
 
| Medida | Valor |
|---|---|
| Arquivo do modelo (float32 → int8) | 7192 B → 3776 B (−47%) |
| Arena (float32 → int8) | 1136 B → 980 B (−14%) |
| Rede neural (float32 / int8) | 466 µs / 1043 µs |
| Processamento espectral (DSP) | ~61 ms |
| Troca de modelo, 90 ensaios | 3,0 a 4,1 s no total; diagnóstico interrompido por 2,65 a 2,88 s |
 
## Limitações
 
- As falhas são **emuladas por PWM**, não por dano mecânico real. Os resultados valem para esse tipo de condição.
- Um único ponto de operação (PWM nominal). Outras cargas e velocidades não foram testadas.
- O modelo é específico de cada motor; o uso cruzado entre motores não generaliza (34,6% e 41,2%).
- O ADXL345 isolado teve desempenho baixo no embarcado, e a diferença em relação ao resultado do Edge Impulse não foi investigada.
- A 100 Hz o acelerômetro só representa sinais até 50 Hz.
- O teste de queda de energia durante a gravação no LittleFS não foi feito. A ativação renomeia o modelo e a configuração em duas operações seguidas, então uma queda entre elas poderia deixá-los em versões diferentes.
- O MQTT não tem autenticação nem TLS (`mqtt://`, porta 1883). O CRC32 detecta corrupção, não impede que alguém na rede envie um modelo. Use em rede de laboratório.
- Uma leitura inválida de sensor é substituída pela última leitura válida e contada, mas não há verificação de faixa física dos valores.
- O rollback volta uma única versão. Se a configuração de boot for inválida, o sistema fica parado até receber uma nova.
- Esta é uma bancada de laboratório, sem validação em ambiente industrial.
 
## Estrutura do repositório
 
```
.
├── src/                 código do firmware (ESP-IDF, C++)
│   ├── main.cpp
│   ├── drivers/         acesso ao barramento I²C
│   ├── sensors/         ISensor, adaptadores (ADXL345, INA219) e fábrica
│   ├── dsp/             características espectrais em tempo de execução
│   ├── model/           ModelManager (TensorFlow Lite Micro)
│   ├── storage/         LittleFS
│   └── system/          SystemController, runtime_config, Wi-Fi/MQTT (net_link), portal e NVS (net_portal, netcfg), secrets.h (não versionado)
├── components/          SDK do Edge Impulse (biblioteca C++ exportada)
├── data/                arquivos gravados no LittleFS (config.json, model.tflite)
├── configs/             configurações prontas por motor (JGB37, JGB37 v2, N20)
├── models/, model/      modelos .tflite exportados do Edge Impulse
├── dataset/             dados de treino e teste (jgb37, n20)
├── edge_impulse/        capturas de tela do projeto no Edge Impulse
├── nodered/             fluxo de reconfiguração (flow_reconfig.json)
├── tools/               scripts de apoio (veja abaixo)
├── logs/                registros dos ensaios e dos testes embarcados
├── platformio.ini, partitions.csv, CMakeLists.txt, sdkconfig.defaults
└── payload_rollback.json   payload usado no teste de rollback
```
 
Scripts em `tools/`:
 
| Script | Uso |
|---|---|
| `make_data.py` | Gera `data/`: `config.json` e `model.tflite` ativos (A) e os payloads de teste `test_a.json` e `test_b.json` (JSON com `config`, `model_b64` e `tag`), calculando `model.size` e `model.crc32` do `.tflite` |
| `make_blob.py` | Gera um arquivo binário com cabeçalho `MDL1` (versão, tamanho e CRC32) seguido do modelo. O firmware atual não lê esse formato: ele recebe JSON com base64 |
| `capture.py` | Captura o log serial por N segundos (descartando os 5 s iniciais) e resume a porcentagem de janelas por classe. Grava em `logs/<nome>.log` |
| `check_equivalence.py` | Compara, em um log, as probabilidades do modelo embutido com as do `ModelManager` e a diferença das características do DSP |
| `nodered_auto.py` | Liga ou desliga o ensaio automático de trocas (A/B a cada 25 s, no máximo 30) editando `~/.node-red/flows.json`. Pare o Node-RED antes |
| `analyze_trials.py` | Resume um CSV de ensaios (média, desvio, mínimo e máximo de cada tempo) |

## Repositórios relacionados

- Nó de atuação (ESP32, Arduino): [Atuador dos motores](https://github.com/Diogovx/jgb37-520_n20_motors_controller)
- Dataset e projeto Edge Impulse: [Coletor de dados](https://github.com/Diogovx/adxl345_ina219_motors_data_collector)

## Referências principais

- Douglass, B. P. *Design Patterns for Embedded Systems in C*. Newnes, 2011.
- Gamma, E. et al. *Design Patterns*. Addison-Wesley, 1995.
- Arciniegas, S. et al. IoT device for detecting abnormal vibrations in motors using TinyML. *Discover Internet of Things*, 2025.

## Autor

Diogo Velozo Xavier. Orientação: Francisco José Rodrigues da Silva Junior. IBMR, 2026.
