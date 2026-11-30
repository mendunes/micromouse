Micromouse - Robô Autônomo Solucionador de Labirintos (ESP32-S3)
Vídeo de demonstração: 
O Micromouse é um robô móvel autônomo de pequeno porte inspirado na categoria clássica do IEEE, projetado para explorar, mapear e resolver labirintos desconhecidos sem intervenção humana. Construído com eletrônica embarcada baseada no ESP32-S3 e chassi compacto modelado no SolidWorks e impresso em 3D, o robô combina sensores laser Time-of-Flight, unidade de medição inercial (IMU), encoders magnéticos e o algoritmo Flood Fill rodando em tempo real, com interface de telemetria via Wi-Fi.
1. Visão Geral do Projeto
Objetivo
Desenvolver uma plataforma robótica autônoma compacta e confiável capaz de:
Mapear as paredes de um labirinto modular (8 x 8 células) conforme avança;
Manter sua localização e orientação com precisão;
Recalcular dinamicamente a rota mais curta até o destino usando o algoritmo Flood Fill;
Exibir o mapa, os sensores e os controles de depuração em tempo real por meio de uma página web hospedada pelo próprio robô.
Estrutura Mecânica (CAD e Impressão 3D)
Modelagem: Projetado no SolidWorks (arquivos .SLDASM e .SLDPRT via Pack and Go, além dos arquivos .STEP e .STL na pasta cad/).
Chassi: Estrutura compacta impressa em 3D (PETG-CF), dimensionada para acomodar a bateria na base (mantendo o centro de gravidade baixo), os motores N20 em paralelo com rodas de borracha (o-ring), a eletrônica protegida internamente e janelas alinhadas para os três sensores laser.
2. Eletrônica Presente no Robô
Lista de Componentes
Componente
Modelo
Função no Robô
 
Microcontrolador
ESP32-S3-WROOM-1
Processamento principal (Dual-Core a 240 MHz). Executa o Flood Fill, o controle PD dos motores, as interrupções dos encoders e o servidor web Wi-Fi.
IMU (Giroscópio e Acelerômetro)
GY-BNO055
Sensor inercial de 9 eixos com fusão de dados embarcada (modo IMUPLUS). Fornece o ângulo de guinada (Yaw) para giros de 90 e 180 graus, retas precisas e aceleração linear para detectar travamentos.
Sensores de Distância (3 unidades)
TOF200C (VL53L0X)
Sensores laser Time-of-Flight posicionados à esquerda, frente e direita para detectar paredes na célula atual sem sofrer interferência de luz ambiente.
Driver de Motor (Ponte H)
Mini L298N (MX1508)
Controla a velocidade (PWM) e o sentido de rotação dos dois motores CC, permitindo freio elétrico ativo (slow-decay).
Motores (2 unidades)
Micro Motores N20 com Encoder Magnético
Motores com caixa de redução metálica e disco magnético acoplado ao eixo traseiro (sensores Hall de quadratura) para medir o avanço de 1 célula em pulsos.
Alimentação e Recarga
Bateria Li-Ion 1S (3,7 V) + Placa Carregadora com Step-Up 5 V
Alimenta os motores e o regulador do ESP32-S3 em 5 V, com chave liga/desliga e recarga via cabo USB.
Indicador Visual
LED RGB Onboard (GPIO 48)
Indica na inicialização se todos os sensores I2C responderam corretamente (Verde = BNO055 e 3 ToFs OK; Laranja = falha em algum sensor).

Arquitetura Elétrica - Dual I2C Isolado
O projeto utiliza os dois barramentos I2C de hardware independentes do ESP32-S3:
I2C-0 (Wire a 400 kHz): Exclusivo para os 3 sensores TOF200C (VL53L0X). Como todos vêm de fábrica no endereço 0x29, o código usa os 3 pinos XSHUT para ligar um sensor por vez no setup() e atribuir endereços únicos: ToF Frontal em 0x30, ToF Esquerdo em 0x31 e ToF Direito em 0x32.
I2C-1 (Wire1 a 100 kHz): Exclusivo para o GY-BNO055 (endereço 0x28 ou 0x29). O BNO055 utiliza clock stretching no protocolo I2C; isolá-lo em seu próprio barramento evita travamentos e conflitos de endereço com os sensores laser.
Mapa de Pinagem (ESP32-S3)
Módulo
Pino do Módulo
GPIO ESP32-S3
Observação
 
3x TOF200C (I2C-0)
SDA / SCL
GPIO 4 / GPIO 5
Barramento Wire a 400 kHz (alimentação 3,3 V)
TOF Frontal
XSHUT
GPIO 6
Endereço dinâmico 0x30
TOF Esquerdo
XSHUT
GPIO 7
Endereço dinâmico 0x31
TOF Direito
XSHUT
GPIO 15
Endereço dinâmico 0x32
GY-BNO055 (I2C-1)
SDA / SCL
GPIO 8 / GPIO 9
Barramento Wire1 a 100 kHz (alimentação 3,3 V)
Ponte H (Motor Esq.)
IN1 / IN2
GPIO 11 / GPIO 10
PWM 1 kHz, 8 bits (freio ativo)
Ponte H (Motor Dir.)
IN3 / IN4
GPIO 12 / GPIO 13
PWM 1 kHz, 8 bits (freio ativo)
Encoder Esquerdo
C1 / C2
GPIO 16 / GPIO 17
Interrupção RISING em C1 (VCC em 3,3 V)
Encoder Direito
C1 / C2
GPIO 18 / GPIO 21
Interrupção RISING em C1 (VCC em 3,3 V)
LED Status Onboard
RGB
GPIO 48
Verde = OK / Laranja = erro de sensor

Observação elétrica: os pinos lógicos do ESP32-S3 trabalham apenas em 3,3 V (não toleram 5 V). Por isso, os encoders dos motores N20, o BNO055 e os três TOF200C são alimentados pelo regulador de 3,3 V.
3. Arquitetura de Software e Lógica do Robô
3.1 Processamento Dual-Core (FreeRTOS)
Para evitar que o tempo de leitura óptica dos lasers (50 ms de timing budget) atrase o controle dos motores ou trave a interface Wi-Fi, o firmware divide as tarefas entre os dois núcleos do ESP32-S3:
Núcleo 0 (taskSensores): Único núcleo que acessa os barramentos Wire e Wire1 (evitando concorrência no I2C). Atualiza continuamente yawBruto, yawAtual, aceleração linear (accelMag) e as distâncias filtradas dos três ToFs. Durante os estados GIRANDO e PAUSA_POS_GIRO, pausa a leitura dos ToFs para ler o BNO055 a 100 Hz sem atrasos.
Núcleo 1 (loop()): Atende as requisições HTTP da página web (server.handleClient()) e executa a máquina de estados e o controle físico em malha fechada a cada 10 ms (100 Hz).
Interrupções de Hardware (IRAM_ATTR): lerEncoderEsq() e lerEncoderDir() são executadas a cada pulso magnético dos motores, somando +1 (frente) ou -1 (ré) em pulsosEsq e pulsosDir.
3.2 Armazenamento do Labirinto na Memória
O mapa de 8 x 8 células (x de 0 a 7, y de 0 a 7, com início em (0,0) no canto inferior esquerdo) ocupa 192 bytes na memória RAM, divididos em 3 matrizes de uint8_t:
paredes[8][8] (Mapa de Paredes com Bitmask): Cada célula guarda 1 byte cujos 4 bits menos significativos representam as 4 paredes ao redor:
Bit 0 (0001 = 1, dir 0): Parede ao Norte (Cima, 0 grau)
Bit 1 (0010 = 2, dir 1): Parede ao Leste (Direita, +90 graus)
Bit 2 (0100 = 4, dir 2): Parede ao Sul (Baixo, 180 graus)
Bit 3 (1000 = 8, dir 3): Parede ao Oeste (Esquerda, -90 graus)
Espelhamento automático: ao registrar ou remover uma parede em uma célula (ex.: Leste de (0,0)), o código atualiza também a parede oposta da célula vizinha (Oeste de (1,0)). As bordas externas do labirinto 8 x 8 são pré-carregadas e protegidas contra remoção.
visitado[8][8]: Guarda 1 nas células onde o robô já parou e executou a leitura dos sensores.
custos[8][8] (Matriz do Flood Fill): Armazena o número mínimo de passos necessários para sair de cada célula (x,y) até o destino (alvoMazeX, alvoMazeY).
Estado de Localização e Odometria Líquida:
Posição discreta: posX, posY e direcaoRobo (0 = Norte, 1 = Leste, 2 = Sul, 3 = Oeste).
Orientação contínua: yawAtual = normalizarAngulo(yawBruto - yawInicial) sempre mantida entre -180 e +180 graus.
Odometria líquida da célula: ao iniciar um passo, o código salva refEncoderCentroCelula = (pulsosEsq + pulsosDir) / 2 e acompanha pulsosLiquidos = mediaAtual - refEncoderCentroCelula. Se o robô der ré ao encostar em uma quina, o saldo líquido diminui automaticamente, evitando contar duas células em um único passo.
3.3 Algoritmo Flood Fill (Wavefront)
O Flood Fill calcula a menor rota propagando custos a partir do destino por todas as passagens livres:
Inicialização: todas as 64 células recebem custo 255 (infinito), exceto o destino:
custos[alvoMazeX][alvoMazeY] = 0
Propagação: enquanto houver alteração (while (mudou)), cada célula já alcançada verifica seus 4 vizinhos (Norte, Leste, Sul, Oeste). Se não houver parede entre eles no bitmask paredes[x][y] e o vizinho tiver custo maior que custos[x][y] + 1, o custo do vizinho passa a ser custos[x][y] + 1.
Decisão de Movimento (analisarCelulaEDecidir()):
O robô mede os 3 sensores ToF na célula atual: se a distância medida estiver entre 0 e limiteParedeCm (padrão 11,0 cm), registra parede; caso contrário, marca passagem livre.
Recalcula o Flood Fill.
Escolhe o vizinho acessível com menor custo. Em caso de empate, segue a ordem de prioridade: Frente, Direita, Esquerda, Meia-volta.
Caminhos ainda não explorados são inicialmente considerados abertos. Sempre que uma parede bloqueia a rota atual, o Flood Fill redireciona o robô para o próximo menor caminho livre. Se não houver nenhuma rota disponível (menorCusto == 255), o robô para.
3.4 Filtragem dos Sensores ToF
Cada VL53L0X passa pela estrutura FiltroToF:
Descarta leituras inválidas (RangeStatus inválido, menor que 15 mm ou maior que 1750 mm).
Aplica mediana de 3 amostras (mediana3) para remover picos isolados.
Suaviza com filtro exponencial (EMA):
valorFiltrado = alpha * mediana + (1 - alpha) * valorAnterior
Reset pós-parada: ao chegar em uma nova célula, resetarFiltrosToF() limpa o histórico e aguarda o estado ESTABILIZANDO_LEITURA (pelo menos 2 leituras novas com o robô parado) antes de decidir.
3.5 Controle Físico dos Motores (100 Hz)
Freio ativo (moverMotores): o PWM da Ponte H opera em modo slow-decay/brake (255 em um terminal e 255 - vel no outro), freando eletricamente os motores quando a velocidade é zerada.
Giro no próprio eixo (GIRANDO): controlador PD guiado apenas pelo BNO055:
PWM_giro = (1,8 * erroYaw) + (4,0 * (erroYaw - erroYawAnterior))Reduz a velocidade nos últimos 15 graus, respeita velGiroMin para vencer o atrito estático e encerra quando o erro absoluto fica menor ou igual a 2,0 graus, seguido de pausa de 150 ms (PAUSA_POS_GIRO).
Avanço de 1 célula (AVANCANDO):
Rampa de aceleração na saída e desaceleração na chegada aos 200 pulsos.
Reta guiada 100% pelo BNO055 via controlador PD (erroYaw * 3.4 + derivYawReta * 1.5).
Recuperação de quina e travamento: se o BNO055 detectar desvio angular acima de 9,5 graus ou se os encoders travarem/patinarem sem aceleração linear, o robô entra em RECUPERANDO_QUINA_RECUO, recua, realinha no BNO055 e completa os pulsos restantes da mesma célula (no máximo 2 tentativas por passo).
3.6 Interface Web Wi-Fi e Direção Inicial
Ao ligar, o ESP32-S3 cria o ponto de acesso Wi-Fi MicroSLAM_Maze (senha 12345678, endereço http://192.168.4.1), oferecendo:
Escolha direta da orientação inicial em (0,0): botões Início: CIMA (Norte 0) e Início: DIREITA (Leste 90), que definem a referência do BNO055 sem girar o robô.
Mapa 8 x 8 em tempo real com paredes confirmadas, células visitadas, custos do Flood Fill, seta de orientação do robô e clique direto na célula para mudar o destino.
Alternância entre modo Debug passo a passo e modo Autônomo, além de ajustes de PWM, limite de parede, pulsos por célula e testes isolados.
4. O que Deu Certo e O que Deu Errado
O que Deu Errado (e Como Foi Resolvido)
Auto-calibração giratória no beco inicial gerava erro de referência
Problema: nas primeiras versões, o robô girava dentro da célula (0,0) fazendo uma varredura de -12 a +12 graus com os sensores ToF para achar a saída e zerar o BNO055. Na prática, reflexos nos pilares e leituras oblíquas nos lasers faziam o robô definir um zero torto logo na largada, propagando erro angular pelo resto do percurso.
Solução: removemos a rotina de calibração no beco. Agora o operador posiciona o robô alinhado em (0,0) e apenas informa na interface web se ele começa apontando para Cima (Norte 0 grau) ou Direita (Leste 90 graus). O BNO055 assume essa referência imediatamente.
Detecção de paredes distantes criava paredes falsas
Problema: tentamos usar o alcance longo dos VL53L0X para estimar paredes a +1, +2 e +3 células de distância. Como o feixe de 25 graus abre com a distância, ele atingia pilares e bordas de corredores, registrando paredes estimadas falsas que desviavam o Flood Fill de caminhos abertos.
Solução: removemos completamente a detecção de paredes distantes (paredesEst) e mantivemos apenas o mapeamento local (parede confirmada se a distância for menor que 11,0 cm na célula atual).
Correção lateral por sensores ToF atrapalhava a reta
Problema: usar os ToFs laterais para centralizar o robô em movimento causava guinadas quando o robô passava por aberturas laterais ou sofria ruído óptico.
Solução: como o GY-BNO055 se mostrou muito mais estável que os ToFs em movimento, passamos o controle de reta para 100% BNO055 (PD) e deixamos o airbag lateral dos ToFs desativado por padrão (opcional via checkbox).
Dupla contagem de células ao encostar em quinas
Problema: quando o robô raspava em uma quina, recuava e avançava novamente, a contagem simples de pulsos somava os dois avanços e fazia o robô achar que tinha andado duas células em vez de uma, descompassando o mapa.
Solução: implementamos a odometria líquida da célula (subtraindo os pulsos de ré da referência central), junto com o limite máximo de 2 recuperações por passo para evitar loops infinitos.
Concorrência no I2C entre os dois núcleos e arrasto no filtro ToF
Problema: chamar bno->getEvent() no Núcleo 1 ao resetar o mapa enquanto o Núcleo 0 lia o mesmo sensor gerava risco de travamento no Wire1. Além disso, o filtro exponencial (EMA) mantinha resíduos da célula anterior logo após a parada.
Solução: concentramos 100% das leituras I2C no Núcleo 0 (o Núcleo 1 usa yawBruto já atualizado) e adicionamos resetarFiltrosToF() com espera de 2 leituras novas paradas antes de decidir.
Bug nas strings da interface web
Problema: faltava o cifrão nas template strings JavaScript das rotas /config, impedindo o envio correto de parâmetros e cliques no mapa para o ESP32-S3.
Solução: sintaxe corrigida no JavaScript, restaurando todos os ajustes em tempo real pelo navegador.
O que Deu Certo
Dual I2C separado (Wire e Wire1): isolar o BNO055 em Wire1 (100 kHz) e os 3x VL53L0X em Wire (400 kHz) eliminou travamentos de comunicação e conflitos de endereço.
Navegação guiada pelo GY-BNO055: no modo IMUPLUS com cristal externo, entregou giros de 90 e 180 graus repetíveis e manteve a orientação estável durante o percurso.
Dual-Core com freio ativo: separar sensores no Núcleo 0 e controle a 100 Hz no Núcleo 1, somado ao PWM com freio elétrico na Mini L298N, garantiu paradas secas sem comprometer o servidor Wi-Fi.
Painel Web Wi-Fi integrado: acompanhar o mapa do Flood Fill em tempo real, usar o modo passo a passo para depuração e ajustar parâmetros sem cabo USB acelerou muito os testes na pista.
5. Como Compilar e Operar
Bibliotecas Necessárias (Arduino IDE ou PlatformIO)
Pacote de placa ESP32 by Espressif Systems (placa: ESP32S3 Dev Module).
Adafruit_VL53L0X
Adafruit_BNO055 e Adafruit Unified Sensor
Procedimento na Pista
Posicione o robô parado e alinhado na célula inicial (0,0) e ligue a chave geral.
Aguarde o LED onboard acender em verde (cerca de 1 segundo).
Conecte o celular ou computador na rede Wi-Fi MicroSLAM_Maze (senha 12345678) e abra http://192.168.4.1.
Clique na direção inicial do robô: Início: CIMA (Norte 0) ou Início: DIREITA (Leste 90).
Opcional: clique em qualquer célula do mapa para mudar o destino (padrão (3,3)).
Clique em Autorizar 1 Passo (Debug) para testar passo a passo ou em MODO AUTÔNOMO para resolver o labirinto sem pausas.
6. Estrutura do Repositório no GitHub
micromouse-microslam/
|-- README.md
|-- firmware/
|   \-- micromouse_esp32s3.ino
|-- cad/
|   |-- solidworks_pack_and_go/
|   |-- montagem_completa.STEP
|   \-- stl/
\-- eletronica/
    \-- esquematico_micromouse.png
7. Código-Fonte Completo (firmware/micromouse_esp32s3.ino)

#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include "Adafruit_VL53L0X.h"
#include <Adafruit_Sensor.h>
#include <Adafruit_BNO055.h>
#include <utility/imumaths.h>


// --- CONFIGURACAO WI-FI ---
const char* ssid = "MicroSLAM_Maze";
const char* password = "12345678";
WebServer server(80);


// --- PINOS DA MONTAGEM ATUAL ---
// Barramento I2C-0 (Wire: 3x TOF200C a 400kHz)
#define TOF_SDA 8
#define TOF_SCL 9
#define XSHUT_ESQ 10     // Endereco dinamico: 0x30
#define XSHUT_FRENTE 11  // Endereco dinamico: 0x31
#define XSHUT_DIR 12     // Endereco dinamico: 0x32


// Barramento I2C-1 (Wire1: GY-BNO055 a 100kHz)
#define BNO_SDA 13
#define BNO_SCL 14


// Ponte H Mini L298N (MX1508)
#define IN1_ESQ 4
#define IN2_ESQ 5
#define IN3_DIR 6
#define IN4_DIR 7


// Encoders Magneticos N20 (3.3V)
#define ENC_ESQ_C1 15
#define ENC_ESQ_C2 16
#define ENC_DIR_C1 17
#define ENC_DIR_C2 18


// LED RGB Onboard (Status)
#define RGB_PIN 48


// --- OBJETOS DOS SENSORES ---
Adafruit_VL53L0X tofFrente = Adafruit_VL53L0X();
Adafruit_VL53L0X tofEsq    = Adafruit_VL53L0X();
Adafruit_VL53L0X tofDir    = Adafruit_VL53L0X();


Adafruit_BNO055 bno28 = Adafruit_BNO055(55, 0x28, &Wire1);
Adafruit_BNO055 bno29 = Adafruit_BNO055(55, 0x29, &Wire1);
Adafruit_BNO055* bno = nullptr;


bool okFrente = false, okEsq = false, okDir = false;
bool okToFs = false, okBNO = false;


// --- LEITURAS DOS SENSORES E ACELEROMETRO ---
volatile float distFrente = -1.0, distEsq = -1.0, distDir = -1.0;
volatile float yawBruto   = 0.0;
volatile float yawAtual   = 0.0;
volatile float yawInicial = 0.0;


volatile float accelMag = 0.0;
volatile float accelPicoPasso = 0.0;
volatile bool moveuPeloAcelerometro = false;
volatile int leiturasFrescasParado = 0;


// Flags para garantir ciclo completo dos 3 ToFs no modo paralelo ao estabilizar parada
volatile bool leuFrenteParado = false;
volatile bool leuEsqParado    = false;
volatile bool leuDirParado    = false;


// --- PARAMETROS CALIBRADOS ---
volatile long pulsosPorCelula       = 200;  // 200 pulsos por celula
volatile float limiteParedeCm       = 11.0; // < 11cm = Parede na celula atual
volatile float alvoFrenteGiroCm     = 6.0;  // Distancia frontal p/ alinhamento opcional
volatile int velGiroMax             = 105;
volatile int velGiroMin             = 72;
volatile bool modoDebug             = true;
volatile bool usarAlinhamentoFrente = false;
volatile bool usarAirbagLateral     = false; // Desligado por padrao: prioridade 100% ao BNO055


// --- MAQUINA DE ESTADOS ---
enum EstadoRobo {
  PARADO,
  ESTABILIZANDO_LEITURA,
  AGUARDANDO_AUTORIZACAO,
  ALINHANDO_FRENTE_PRE_GIRO,
  GIRANDO,
  PAUSA_POS_GIRO,
  AVANCANDO,
  RECUPERANDO_QUINA_RECUO,
  ALINHANDO_FRENTE_POS_AVANCO
};
volatile EstadoRobo estadoAtual = PARADO;


// --- FILTRO RAPIDO DOS SENSORES TOF ---
struct FiltroToF {
  float valorFiltrado = -1.0;
  float historico[3] = {0.0, 0.0, 0.0};
  int indiceHist = 0;
  int validasSeguidas = 0;
  int invalidasSeguidas = 0;
};
FiltroToF fFrente, fEsq, fDir;


void resetarFiltrosToF() {
  fFrente.valorFiltrado = -1.0; fFrente.validasSeguidas = 0; fFrente.invalidasSeguidas = 0;
  fEsq.valorFiltrado    = -1.0; fEsq.validasSeguidas    = 0; fEsq.invalidasSeguidas    = 0;
  fDir.valorFiltrado    = -1.0; fDir.validasSeguidas    = 0; fDir.invalidasSeguidas    = 0;
  leiturasFrescasParado = 0;
  leuFrenteParado = false;
  leuEsqParado    = false;
  leuDirParado    = false;
}


float mediana3(float a, float b, float c) {
  if ((a <= b && b <= c) || (c <= b && b <= a)) return b;
  if ((b <= a && a <= c) || (c <= a && a <= b)) return a;
  return c;
}


// Filtra leituras do VL53L0X com reacao imediata em saltos (> 4 cm) e suavizacao em regime estavel
float filtrarToF(int rawMm, int rangeStatus, FiltroToF &f, float alphaCustom) {
  bool invalida = (rangeStatus != 0 && rangeStatus != 2) ||
                  (rawMm >= 8190) ||
                  (rawMm < 15) ||
                  (rawMm > 1750);
  if (invalida) {
    f.validasSeguidas = 0;
    f.invalidasSeguidas++;
    if (f.invalidasSeguidas >= 2) f.valorFiltrado = -1.0;
    return f.valorFiltrado;
  }
  f.invalidasSeguidas = 0;
  float cm = rawMm / 10.0;
  f.historico[f.indiceHist] = cm;
  f.indiceHist = (f.indiceHist + 1) % 3;
  f.validasSeguidas++;


  // Reacao instantanea na primeira leitura ou em mudancas bruscas (> 4 cm)
  if (f.validasSeguidas == 1 || f.valorFiltrado < 0 || fabs(cm - f.valorFiltrado) > 4.0) {
    f.historico[0] = cm; f.historico[1] = cm; f.historico[2] = cm;
    f.valorFiltrado = cm;
    return f.valorFiltrado;
  }


  float medVal = mediana3(f.historico[0], f.historico[1], f.historico[2]);
  f.valorFiltrado = (alphaCustom * medVal) + ((1.0 - alphaCustom) * f.valorFiltrado);
  return f.valorFiltrado;
}


float normalizarAngulo(float ang) {
  while (ang > 180.0) ang -= 360.0;
  while (ang <= -180.0) ang += 360.0;
  return ang;
}


// --- ENCODERS E MOTORES ---
volatile long pulsosEsq = 0;
volatile long pulsosDir = 0;


void IRAM_ATTR lerEncoderEsq() {
  if (digitalRead(ENC_ESQ_C2) == HIGH) pulsosEsq = pulsosEsq + 1;
  else pulsosEsq = pulsosEsq - 1;
}


void IRAM_ATTR lerEncoderDir() {
  if (digitalRead(ENC_DIR_C2) == LOW) pulsosDir = pulsosDir + 1;
  else pulsosDir = pulsosDir - 1;
}


void moverMotores(int velEsq, int velDir) {
  velEsq = constrain(velEsq, -255, 255);
  velDir = constrain(velDir, -255, 255);


  if (velEsq >= 0) {
    ledcWrite(IN1_ESQ, 255);
    ledcWrite(IN2_ESQ, 255 - velEsq);
  } else {
    ledcWrite(IN1_ESQ, 255 + velEsq);
    ledcWrite(IN2_ESQ, 255);
  }


  if (velDir >= 0) {
    ledcWrite(IN3_DIR, 255);
    ledcWrite(IN4_DIR, 255 - velDir);
  } else {
    ledcWrite(IN3_DIR, 255 + velDir);
    ledcWrite(IN4_DIR, 255);
  }
}


// --- LABIRINTO E FLOOD FILL (APENAS PAREDES LOCAIS) ---
const int TAM_MAZE = 8;
uint8_t paredes[TAM_MAZE][TAM_MAZE];   // Bitmask: 1=Norte, 2=Leste, 4=Sul, 8=Oeste
uint8_t visitado[TAM_MAZE][TAM_MAZE];  // 0=Nao visitada, 1=Visitada
uint8_t custos[TAM_MAZE][TAM_MAZE];    // Distancia Flood Fill ate o alvo


int posX = 0, posY = 0;
int direcaoInicialEscolhida = 0; // 0 = Cima (Norte 0), 1 = Direita (Leste 90)
int direcaoRobo = 0;             // 0=Norte(0), 1=Leste(90), 2=Sul(180), 3=Oeste(-90)
int alvoMazeX = 3, alvoMazeY = 3;


int proxDirPlanejada = 0;
int proxXPlanejado = 0, proxYPlanejado = 0;
bool avancarAposGiro = true;
bool testeIsoladoAtivo = false;
String textoIntencao = "Escolha a direcao inicial em (0,0): CIMA (Norte) ou DIREITA (Leste).";


unsigned long tempoInicioEstado = 0;
unsigned long ultimoCheckStall = 0;
long pulsosUltimoCheckStall = 0;
int ladoQuinaDetectada = 0;


float alvoYaw = 0.0;
float erroYawAnterior = 0.0;
float erroYawRetaAnterior = 0.0;
int contadorEstabilidade = 0;


// Protecoes contra loops infinitos
const int MAX_TENTATIVAS_QUINA = 2;
const int MAX_REALINHAMENTOS   = 2;
int tentativasRecuperacaoPasso = 0;
int tentativasRealinhamento    = 0;


// Odometria Liquida da Celula (Impede que re + frente conte como 2 celulas)
long refEncoderCentroCelula = 0;
bool passoEmAndamento = false;


// --- FUNCOES DE PAREDES LOCAIS ---
void registrarParede(int x, int y, int dirAbs) {
  if (x < 0 || x >= TAM_MAZE || y < 0 || y >= TAM_MAZE) return;
  paredes[x][y] |= (1 << dirAbs);


  int nx = x + (dirAbs == 1 ? 1 : (dirAbs == 3 ? -1 : 0));
  int ny = y + (dirAbs == 0 ? 1 : (dirAbs == 2 ? -1 : 0));
  int dirOposta = (dirAbs + 2) % 4;
  if (nx >= 0 && nx < TAM_MAZE && ny >= 0 && ny < TAM_MAZE) {
    paredes[nx][ny] |= (1 << dirOposta);
  }
}


void removerParede(int x, int y, int dirAbs) {
  if (x < 0 || x >= TAM_MAZE || y < 0 || y >= TAM_MAZE) return;
  if ((dirAbs == 0 && y == TAM_MAZE - 1) || (dirAbs == 1 && x == TAM_MAZE - 1) ||
      (dirAbs == 2 && y == 0)            || (dirAbs == 3 && x == 0)) return;


  paredes[x][y] &= ~(1 << dirAbs);


  int nx = x + (dirAbs == 1 ? 1 : (dirAbs == 3 ? -1 : 0));
  int ny = y + (dirAbs == 0 ? 1 : (dirAbs == 2 ? -1 : 0));
  int dirOposta = (dirAbs + 2) % 4;
  if (nx >= 0 && nx < TAM_MAZE && ny >= 0 && ny < TAM_MAZE) {
    paredes[nx][ny] &= ~(1 << dirOposta);
  }
}


String atualizarParedeSensor(int origX, int origY, int dirAbs, float distCm, const char* nomeSensor) {
  if (distCm > 0.0 && distCm < limiteParedeCm) {
    registrarParede(origX, origY, dirAbs);
    return String(nomeSensor) + ":Parede(" + String(distCm, 1) + "cm) ";
  } else {
    removerParede(origX, origY, dirAbs);
    return String(nomeSensor) + ":Livre ";
  }
}


// --- ALGORITMO FLOOD FILL (WAVEFRONT) ---
void recalcularCustosFloodFill() {
  for (int x = 0; x < TAM_MAZE; x++) {
    for (int y = 0; y < TAM_MAZE; y++) {
      custos[x][y] = 255;
    }
  }
  custos[alvoMazeX][alvoMazeY] = 0;


  bool mudou = true;
  while (mudou) {
    mudou = false;
    for (int x = 0; x < TAM_MAZE; x++) {
      for (int y = 0; y < TAM_MAZE; y++) {
        if (custos[x][y] == 255) continue;
        uint8_t cAtual = custos[x][y];
        uint8_t p = paredes[x][y];


        if (!(p & 1) && y + 1 < TAM_MAZE && custos[x][y + 1] > cAtual + 1) {
          custos[x][y + 1] = cAtual + 1; mudou = true;
        }
        if (!(p & 2) && x + 1 < TAM_MAZE && custos[x + 1][y] > cAtual + 1) {
          custos[x + 1][y] = cAtual + 1; mudou = true;
        }
        if (!(p & 4) && y - 1 >= 0 && custos[x][y - 1] > cAtual + 1) {
          custos[x][y - 1] = cAtual + 1; mudou = true;
        }
        if (!(p & 8) && x - 1 >= 0 && custos[x - 1][y] > cAtual + 1) {
          custos[x - 1][y] = cAtual + 1; mudou = true;
        }
      }
    }
  }
}


// --- DEFINE DIRECAO INICIAL (0=CIMA / 1=DIREITA) E REFERENCIA O BNO055 SEM GIRAR ---
void definirInicioEResetar(int dirInicial, bool analisarAgora) {
  moverMotores(0, 0);
  estadoAtual = PARADO;


  if (dirInicial != 0 && dirInicial != 1) dirInicial = 0;
  direcaoInicialEscolhida = dirInicial;


  for (int x = 0; x < TAM_MAZE; x++) {
    for (int y = 0; y < TAM_MAZE; y++) {
      paredes[x][y] = 0;
      visitado[x][y] = 0;
      if (y == TAM_MAZE - 1) paredes[x][y] |= 1;
      if (x == TAM_MAZE - 1) paredes[x][y] |= 2;
      if (y == 0)            paredes[x][y] |= 4;
      if (x == 0)            paredes[x][y] |= 8;
    }
  }


  posX = 0; posY = 0;
  direcaoRobo = direcaoInicialEscolhida;


  // Referencia o BNO055 usando yawBruto ja atualizado pelo Nucleo 0
  float angulosCardeais[4] = {0.0, 90.0, 180.0, -90.0};
  alvoYaw = angulosCardeais[direcaoRobo];
  yawInicial = normalizarAngulo(yawBruto - alvoYaw);
  yawAtual = alvoYaw;


  pulsosEsq = 0; pulsosDir = 0;
  refEncoderCentroCelula = 0;
  passoEmAndamento = false;
  testeIsoladoAtivo = false;
  tentativasRecuperacaoPasso = 0;
  tentativasRealinhamento = 0;


  resetarFiltrosToF();
  recalcularCustosFloodFill();


  String nomeDir = (direcaoRobo == 0) ? "CIMA (Norte 0)" : "DIREITA (Leste 90)";
  textoIntencao = "Inicio em (0,0) apontando para " + nomeDir + ". BNO referenciado.";


  if (analisarAgora) {
    tempoInicioEstado = millis();
    estadoAtual = ESTABILIZANDO_LEITURA;
  }
}


void iniciarAvancoCelula(bool novoPassoCompleto) {
  if (novoPassoCompleto || !passoEmAndamento) {
    refEncoderCentroCelula = (pulsosEsq + pulsosDir) / 2;
    passoEmAndamento = true;
    accelPicoPasso = 0.0;
    moveuPeloAcelerometro = false;
    tentativasRecuperacaoPasso = 0;
  }
  erroYawRetaAnterior = normalizarAngulo(alvoYaw - yawAtual);
  ultimoCheckStall = millis();
  pulsosUltimoCheckStall = ((pulsosEsq + pulsosDir) / 2) - refEncoderCentroCelula;
  tempoInicioEstado = millis();
  estadoAtual = AVANCANDO;
}


void iniciarGiroParaDirecao(int novaDir, bool avancarDepois, bool novoPasso) {
  direcaoRobo = novaDir;
  float angulosCardeais[4] = {0.0, 90.0, 180.0, -90.0};
  alvoYaw = angulosCardeais[direcaoRobo];
  avancarAposGiro = avancarDepois;
  erroYawAnterior = normalizarAngulo(alvoYaw - yawAtual);
  tempoInicioEstado = millis();


  if (abs(erroYawAnterior) <= 2.5) {
    if (avancarAposGiro) {
      iniciarAvancoCelula(novoPasso);
    } else if (testeIsoladoAtivo) {
      testeIsoladoAtivo = false;
      estadoAtual = PARADO;
      textoIntencao = "Giro isolado concluido.";
    } else {
      resetarFiltrosToF();
      tempoInicioEstado = millis();
      estadoAtual = ESTABILIZANDO_LEITURA;
    }
  } else {
    estadoAtual = GIRANDO;
  }
}


void dispararMovimentoPlanejado() {
  testeIsoladoAtivo = false;
  tentativasRealinhamento = 0;
  bool temParedeFrenteAgora = (distFrente > 0 && distFrente < limiteParedeCm);
  bool vaiGirar = (proxDirPlanejada != direcaoRobo);


  if (usarAlinhamentoFrente && vaiGirar && temParedeFrenteAgora) {
    tempoInicioEstado = millis();
    contadorEstabilidade = 0;
    estadoAtual = ALINHANDO_FRENTE_PRE_GIRO;
  } else {
    iniciarGiroParaDirecao(proxDirPlanejada, true, true);
  }
}


void analisarCelulaEDecidir() {
  float angulosCardeais[4] = {0.0, 90.0, 180.0, -90.0};
  alvoYaw = angulosCardeais[direcaoRobo];
  float desvioAngulo = abs(normalizarAngulo(alvoYaw - yawAtual));


  if (desvioAngulo > 6.5 && tentativasRealinhamento < MAX_REALINHAMENTOS) {
    tentativasRealinhamento++;
    textoIntencao = "Robo desalinhado (" + String(yawAtual, 1) + " deg). Realinhando pelo BNO055...";
    iniciarGiroParaDirecao(direcaoRobo, false, false);
    return;
  }
  tentativasRealinhamento = 0;


  visitado[posX][posY] = 1;


  String infoF = atualizarParedeSensor(posX, posY, direcaoRobo, distFrente, "F");
  String infoD = atualizarParedeSensor(posX, posY, (direcaoRobo + 1) % 4, distDir, "D");
  String infoE = atualizarParedeSensor(posX, posY, (direcaoRobo + 3) % 4, distEsq, "E");


  recalcularCustosFloodFill();


  if (posX == alvoMazeX && posY == alvoMazeY) {
    moverMotores(0, 0);
    textoIntencao = "CHEGOU AO DESTINO (" + String(posX) + "," + String(posY) + "). " + infoE + infoF + infoD;
    estadoAtual = PARADO;
    return;
  }


  int ordemPrioridade[4] = {0, 1, 3, 2};
  int melhorDir = direcaoRobo;
  uint8_t menorCusto = 255;
  int dx[4] = {0, 1, 0, -1};
  int dy[4] = {1, 0, -1, 0};
  uint8_t bitParede[4] = {1, 2, 4, 8};


  for (int i = 0; i < 4; i++) {
    int dirCand = (direcaoRobo + ordemPrioridade[i]) % 4;
    if (!(paredes[posX][posY] & bitParede[dirCand])) {
      int nx = posX + dx[dirCand];
      int ny = posY + dy[dirCand];
      if (nx >= 0 && nx < TAM_MAZE && ny >= 0 && ny < TAM_MAZE) {
        if (custos[nx][ny] < menorCusto) {
          menorCusto = custos[nx][ny];
          melhorDir = dirCand;
        }
      }
    }
  }


  if (menorCusto == 255) {
    moverMotores(0, 0);
    textoIntencao = "SEM CAMINHO LIVRE ate (" + String(alvoMazeX) + "," + String(alvoMazeY) + "). " + infoE + infoF + infoD;
    estadoAtual = PARADO;
    return;
  }


  proxDirPlanejada = melhorDir;
  proxXPlanejado = posX + dx[melhorDir];
  proxYPlanejado = posY + dy[melhorDir];


  String acaoGiro = "Seguir Reto";
  int diffDir = (proxDirPlanejada - direcaoRobo + 4) % 4;
  if (diffDir == 1) acaoGiro = "Girar DIREITA (+90)";
  else if (diffDir == 3) acaoGiro = "Girar ESQUERDA (-90)";
  else if (diffDir == 2) acaoGiro = "MEIA-VOLTA (180)";


  textoIntencao = infoE + infoF + infoD + "-> " + acaoGiro +
                  " para (" + String(proxXPlanejado) + "," + String(proxYPlanejado) + ")";


  if (modoDebug) {
    estadoAtual = AGUARDANDO_AUTORIZACAO;
  } else {
    dispararMovimentoPlanejado();
  }
}


bool executarPassoAlinhamentoFrontal() {
  if (millis() - tempoInicioEstado > 1200 || distFrente < 0 || distFrente > limiteParedeCm + 5.0) {
    moverMotores(0, 0);
    return true;
  }


  float erroCm = distFrente - alvoFrenteGiroCm;


  if (abs(erroCm) <= 0.5) {
    moverMotores(0, 0);
    contadorEstabilidade++;
    if (contadorEstabilidade >= 5) return true;
    return false;
  }
  contadorEstabilidade = 0;


  int pwm = constrain((int)(erroCm * 26.0), -105, 105);
  int pwmMin = 72;
  if (pwm > 0 && pwm < pwmMin) pwm = pwmMin;
  if (pwm < 0 && pwm > -pwmMin) pwm = -pwmMin;


  float erroYaw = normalizarAngulo(alvoYaw - yawAtual);
  int corr = constrain((int)(erroYaw * 2.5), -25, 25);


  moverMotores(pwm + corr, pwm - corr);
  return false;
}


// --- MALHA FECHADA DE CONTROLE FISICO (100Hz) ---
void atualizarFisica() {
  if (estadoAtual == ALINHANDO_FRENTE_PRE_GIRO) {
    if (executarPassoAlinhamentoFrontal()) {
      iniciarGiroParaDirecao(proxDirPlanejada, true, true);
    }
    return;
  }


  if (estadoAtual == GIRANDO) {
    float erroYaw = normalizarAngulo(alvoYaw - yawAtual);
    float derivadaErro = erroYaw - erroYawAnterior;
    erroYawAnterior = erroYaw;


    if (abs(erroYaw) <= 2.0 || (millis() - tempoInicioEstado > 2500)) {
      moverMotores(0, 0);
      tempoInicioEstado = millis();
      estadoAtual = PAUSA_POS_GIRO;
      return;
    }


    float calcPwm = (erroYaw * 1.8) + (derivadaErro * 4.0);
    int pwm = constrain((int)calcPwm, -velGiroMax, velGiroMax);


    int limiteFinal = min((int)velGiroMax, (int)velGiroMin + 12);
    if (abs(erroYaw) < 15.0) {
      pwm = constrain(pwm, -limiteFinal, limiteFinal);
    }


    if (pwm > 0 && pwm < velGiroMin) pwm = velGiroMin;
    if (pwm < 0 && pwm > -velGiroMin) pwm = -velGiroMin;


    moverMotores(pwm, -pwm);
    return;
  }


  if (estadoAtual == PAUSA_POS_GIRO) {
    moverMotores(0, 0);
    if (millis() - tempoInicioEstado >= 150) {
      if (avancarAposGiro) {
        iniciarAvancoCelula(!passoEmAndamento);
      } else if (testeIsoladoAtivo) {
        testeIsoladoAtivo = false;
        estadoAtual = PARADO;
        textoIntencao = "Giro isolado concluido (" + String(yawAtual, 1) + " deg).";
      } else {
        resetarFiltrosToF();
        tempoInicioEstado = millis();
        estadoAtual = ESTABILIZANDO_LEITURA;
      }
    }
    return;
  }


  if (estadoAtual == AVANCANDO) {
    long mediaEncodersAtual = (pulsosEsq + pulsosDir) / 2;
    long pulsosLiquidos = mediaEncodersAtual - refEncoderCentroCelula;
    long faltaPulsos = pulsosPorCelula - pulsosLiquidos;


    float erroYaw = normalizarAngulo(alvoYaw - yawAtual);
    float derivYawReta = erroYaw - erroYawRetaAnterior;
    erroYawRetaAnterior = erroYaw;


    if (abs(erroYaw) > 9.5) {
      moverMotores(0, 0);
      tentativasRecuperacaoPasso++;
      if (tentativasRecuperacaoPasso > MAX_TENTATIVAS_QUINA) {
        passoEmAndamento = false;
        testeIsoladoAtivo = false;
        textoIntencao = "Limite de recuperacao de quina atingido. Reanalisando celula...";
        resetarFiltrosToF();
        tempoInicioEstado = millis();
        estadoAtual = ESTABILIZANDO_LEITURA;
        return;
      }
      ladoQuinaDetectada = (erroYaw < 0) ? 1 : -1;
      textoIntencao = "QUINA DETECTADA (" + String(-erroYaw, 1) + " deg). Recuando e realinhando...";
      tempoInicioEstado = millis();
      estadoAtual = RECUPERANDO_QUINA_RECUO;
      return;
    }


    if (millis() - ultimoCheckStall >= 280) {
      long avancoRecente = pulsosLiquidos - pulsosUltimoCheckStall;
      pulsosUltimoCheckStall = pulsosLiquidos;
      ultimoCheckStall = millis();


      bool rodasTravadas = (avancoRecente < 4 && pulsosLiquidos < (pulsosPorCelula - 15));
      bool rodasPatinandoPreso = (pulsosLiquidos > 80 && !moveuPeloAcelerometro && okBNO);


      if (rodasTravadas || rodasPatinandoPreso) {
        moverMotores(0, 0);
        tentativasRecuperacaoPasso++;
        if (tentativasRecuperacaoPasso > MAX_TENTATIVAS_QUINA) {
          passoEmAndamento = false;
          testeIsoladoAtivo = false;
          textoIntencao = "Travamento persistente detectado. Parando por seguranca.";
          estadoAtual = PARADO;
          return;
        }
        ladoQuinaDetectada = 0;
        textoIntencao = "TRAVAMENTO DETECTADO. Recuando e tentando completar a celula...";
        tempoInicioEstado = millis();
        estadoAtual = RECUPERANDO_QUINA_RECUO;
        return;
      }
    }


    bool atingiuParedeFrontal = (usarAlinhamentoFrente && pulsosLiquidos > (pulsosPorCelula * 0.55) &&
                                 distFrente > 0 && distFrente <= alvoFrenteGiroCm + 0.4);


    if (faltaPulsos <= 4 || atingiuParedeFrontal) {
      moverMotores(0, 0);


      if (testeIsoladoAtivo) {
        testeIsoladoAtivo = false;
        passoEmAndamento = false;
        refEncoderCentroCelula = mediaEncodersAtual;
        textoIntencao = "Teste isolado concluido (" + String(pulsosLiquidos) + " pulsos).";
        estadoAtual = PARADO;
        return;
      }


      bool passoLiquidoConfirmado =
          (pulsosLiquidos >= (pulsosPorCelula * 0.65)) &&
          (!okBNO || moveuPeloAcelerometro || pulsosLiquidos >= (pulsosPorCelula * 0.85));


      if (passoLiquidoConfirmado) {
        posX = proxXPlanejado;
        posY = proxYPlanejado;
        refEncoderCentroCelula = mediaEncodersAtual;
        passoEmAndamento = false;
      } else {
        textoIntencao = "Deslocamento insuficiente (" + String(pulsosLiquidos) + " pulsos). Mantendo celula (" + String(posX) + "," + String(posY) + ").";
      }


      resetarFiltrosToF();


      if (usarAlinhamentoFrente && distFrente > 0 && distFrente < limiteParedeCm) {
        tempoInicioEstado = millis();
        contadorEstabilidade = 0;
        estadoAtual = ALINHANDO_FRENTE_POS_AVANCO;
      } else {
        tempoInicioEstado = millis();
        estadoAtual = ESTABILIZANDO_LEITURA;
      }
      return;
    }


    int velDesacel = constrain((int)(faltaPulsos * 2.0), 85, 150);
    int velAcel    = constrain(85 + (int)(max(0L, pulsosLiquidos) * 1.6), 85, 150);
    int velBase    = min(velDesacel, velAcel);


    if (distFrente > 0 && distFrente < 10.0) {
      velBase = min(velBase, 92);
    }


    float correcaoBNO = (erroYaw * 3.4) + (derivYawReta * 1.5);


    float correcaoParedeLateral = 0.0;
    if (usarAirbagLateral) {
      if (distEsq > 0 && distEsq < 3.5) correcaoParedeLateral += (3.5 - distEsq) * 4.5;
      if (distDir > 0 && distDir < 3.5) correcaoParedeLateral -= (3.5 - distDir) * 4.5;
    }


    int correcao = constrain((int)(correcaoBNO + correcaoParedeLateral), -60, 60);
    moverMotores(velBase + correcao, velBase - correcao);
    return;
  }


  if (estadoAtual == RECUPERANDO_QUINA_RECUO) {
    if (millis() - tempoInicioEstado < 420) {
      int desvioRe = ladoQuinaDetectada * 20;
      moverMotores(-95 - desvioRe, -95 + desvioRe);
    } else {
      moverMotores(0, 0);
      erroYawAnterior = normalizarAngulo(alvoYaw - yawAtual);
      tempoInicioEstado = millis();
      avancarAposGiro = true;
      estadoAtual = GIRANDO;
    }
    return;
  }


  if (estadoAtual == ALINHANDO_FRENTE_POS_AVANCO) {
    if (executarPassoAlinhamentoFrontal()) {
      refEncoderCentroCelula = (pulsosEsq + pulsosDir) / 2;
      if (testeIsoladoAtivo) {
        testeIsoladoAtivo = false;
        estadoAtual = PARADO;
        textoIntencao = "Alinhamento frontal isolado concluido.";
      } else {
        resetarFiltrosToF();
        tempoInicioEstado = millis();
        estadoAtual = ESTABILIZANDO_LEITURA;
      }
    }
    return;
  }


  moverMotores(0, 0);
}


// --- TASK DOS SENSORES (NUCLEO 0 - UNICO ACESSO AO I2C, LEITURA PARALELA RAPIDA) ---
void taskSensores(void * pvParameters) {
  for (;;) {
    // 1. Leitura rapida do BNO055 (Wire1)
    if (okBNO && bno != nullptr) {
      sensors_event_t ev;
      bno->getEvent(&ev);
      yawBruto = ev.orientation.x;
      yawAtual = normalizarAngulo(yawBruto - yawInicial);


      imu::Vector<3> linAcc = bno->getVector(Adafruit_BNO055::VECTOR_LINEARACCEL);
      float mag = sqrt(linAcc.x() * linAcc.x() + linAcc.y() * linAcc.y());
      accelMag = mag;
      if (mag > accelPicoPasso) {
        accelPicoPasso = mag;
      }
      if (estadoAtual == AVANCANDO && mag > 0.18) {
        moveuPeloAcelerometro = true;
      }
    }


    // Durante giro, prioriza 100% o BNO055 sem ocupar tempo com os ToFs
    if (estadoAtual == GIRANDO || estadoAtual == PAUSA_POS_GIRO) {
      vTaskDelay(5 / portTICK_PERIOD_MS);
      continue;
    }


    // 2. Leitura nao-bloqueante dos 3 ToFs em modo continuo paralelo (20ms HIGH_SPEED)
    bool apenasFrontal = (estadoAtual == ALINHANDO_FRENTE_PRE_GIRO ||
                          estadoAtual == ALINHANDO_FRENTE_POS_AVANCO);


    if (okFrente && tofFrente.isRangeComplete()) {
      uint16_t mm = tofFrente.readRangeResult();
      uint8_t st  = tofFrente.readRangeStatus();
      distFrente = filtrarToF(mm, st, fFrente, 0.75);
      if (estadoAtual == ESTABILIZANDO_LEITURA) leuFrenteParado = true;
    }


    if (!apenasFrontal) {
      if (okEsq && tofEsq.isRangeComplete()) {
        uint16_t mm = tofEsq.readRangeResult();
        uint8_t st  = tofEsq.readRangeStatus();
        distEsq = filtrarToF(mm, st, fEsq, 0.75);
        if (estadoAtual == ESTABILIZANDO_LEITURA) leuEsqParado = true;
      }


      if (okDir && tofDir.isRangeComplete()) {
        uint16_t mm = tofDir.readRangeResult();
        uint8_t st  = tofDir.readRangeStatus();
        distDir = filtrarToF(mm, st, fDir, 0.75);
        if (estadoAtual == ESTABILIZANDO_LEITURA) leuDirParado = true;
      }


      if (estadoAtual == ESTABILIZANDO_LEITURA) {
        bool cicloCompleto = (!okFrente || leuFrenteParado) &&
                             (!okEsq    || leuEsqParado) &&
                             (!okDir    || leuDirParado);
        if (cicloCompleto && (okFrente || okEsq || okDir)) {
          leiturasFrescasParado = leiturasFrescasParado + 1;
          leuFrenteParado = false;
          leuEsqParado    = false;
          leuDirParado    = false;
        }
      }
    }


    vTaskDelay(5 / portTICK_PERIOD_MS);
  }
}


// --- INTERFACE WEB SIMPLES ---
const char PAGINA_HTML[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Micromouse</title>
  <style>
    * { box-sizing: border-box; font-family: sans-serif; }
    body { margin: 0; padding: 10px; background: #fff; color: #111; }
    .box { max-width: 740px; margin: 0 auto 10px auto; padding: 10px; border: 1px solid #bbb; }
    .row { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; }
    button { padding: 8px 10px; border: 1px solid #666; background: #eee; color: #111; cursor: pointer; font-weight: bold; }
    button.ativo { background: #111; color: #fff; }
    button.parar { background: #c00; color: #fff; border-color: #900; }
    button.auto { background: #070; color: #fff; border-color: #050; }
    .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; max-width: 740px; margin: 0 auto 10px auto; }
    .card { border: 1px solid #bbb; padding: 6px; text-align: center; }
    .card.parede { background: #fdd; border-color: #c00; }
    .card.livre { background: #dfd; border-color: #070; }
    .card span, .card small { display: block; font-size: 12px; }
    .main { display: flex; flex-wrap: wrap; gap: 12px; max-width: 740px; margin: 0 auto; justify-content: center; }
    #mazeCanvas { border: 1px solid #333; cursor: pointer; }
    .cfg { border: 1px solid #bbb; padding: 10px; width: 340px; font-size: 13px; }
    .linha { display: flex; align-items: center; justify-content: space-between; gap: 4px; margin: 4px 0 8px 0; }
    .linha input { width: 65px; text-align: center; padding: 3px; }
  </style>
</head>
<body>


  <div class="box">
    <div><strong id="txtEstado">ESTADO: PARADO</strong></div>
    <div id="txtIntencao" style="margin: 6px 0;">Carregando...</div>


    <div style="margin: 8px 0; padding-top: 6px; border-top: 1px solid #ddd;">
      <small>Direcao inicial em (0,0) (referencia o BNO055 sem girar):</small>
      <div class="row">
        <button id="btnIniCima" class="ativo" onclick="cmd('inicio_cima')">Inicio: CIMA (Norte 0)</button>
        <button id="btnIniDir" onclick="cmd('inicio_dir')">Inicio: DIREITA (Leste 90)</button>
      </div>
    </div>


    <div class="row" style="padding-top: 6px; border-top: 1px solid #ddd;">
      <button class="auto" onclick="cmd('autonomo')">MODO AUTONOMO</button>
      <button onclick="cmd('autorizar')">Autorizar 1 Passo (Debug)</button>
      <button onclick="cmd('analisar')">Ler Sensores</button>
      <button class="parar" onclick="cmd('parar')">PARAR</button>
      <button onclick="cmd('reset')">Zerar Mapa</button>
    </div>


    <div class="row" style="font-size: 13px; margin-top: 8px;">
      <label><input type="checkbox" id="chkDebug" checked onchange="salvarCfg()"> Modo Debug</label>
      <label><input type="checkbox" id="chkAlinhar" onchange="salvarCfg()"> Alinhar Frente (6cm)</label>
      <label><input type="checkbox" id="chkAirbag" onchange="salvarCfg()"> Airbag Lateral ToF</label>
    </div>
  </div>


  <div class="grid">
    <div class="card" id="cardEsq"><span>ToF Esquerdo</span><strong id="vEsq">---</strong><small id="stEsq">---</small></div>
    <div class="card" id="cardFrente"><span>ToF Frontal</span><strong id="vFrente">---</strong><small id="stFrente">---</small></div>
    <div class="card" id="cardDir"><span>ToF Direito</span><strong id="vDir">---</strong><small id="stDir">---</small></div>
    <div class="card"><span>BNO Yaw (Alvo) | Accel</span><strong id="vYaw">0</strong></div>
    <div class="card"><span>Pulsos Passo</span><strong id="vPulsosPasso">0 / 200</strong></div>
    <div class="card"><span>Celula -> Alvo</span><strong id="vCelula">(0,0) -> (3,3)</strong></div>
  </div>


  <div class="main">
    <div>
      <canvas id="mazeCanvas" width="360" height="360"></canvas>
      <div style="font-size: 12px; margin-top: 4px;">Clique em uma celula do mapa para mudar o destino.</div>
    </div>


    <div class="cfg">
      <strong>Parametros</strong>


      <div style="margin-top: 6px;">Vel. Max Giro (PWM 60 a 220):</div>
      <div class="linha">
        <button onclick="ajVal('inpVelGiro', -15, 60, 220, true)">-15</button>
        <button onclick="ajVal('inpVelGiro', -5, 60, 220, true)">-5</button>
        <input type="number" id="inpVelGiro" value="105" onchange="salvarCfg()">
        <button onclick="ajVal('inpVelGiro', 5, 60, 220, true)">+5</button>
        <button onclick="ajVal('inpVelGiro', 15, 60, 220, true)">+15</button>
      </div>


      <div>Forca Min Giro (PWM 50 a 130):</div>
      <div class="linha">
        <button onclick="ajVal('inpVelGiroMin', -10, 50, 130, true)">-10</button>
        <button onclick="ajVal('inpVelGiroMin', -2, 50, 130, true)">-2</button>
        <input type="number" id="inpVelGiroMin" value="72" onchange="salvarCfg()">
        <button onclick="ajVal('inpVelGiroMin', 2, 50, 130, true)">+2</button>
        <button onclick="ajVal('inpVelGiroMin', 10, 50, 130, true)">+10</button>
      </div>


      <div>Limite Parede (cm):</div>
      <div class="linha">
        <button onclick="ajVal('inpLimParede', -2, 5, 30, false)">-2</button>
        <button onclick="ajVal('inpLimParede', -0.5, 5, 30, false)">-0.5</button>
        <input type="number" step="0.5" id="inpLimParede" value="11.0" onchange="salvarCfg()">
        <button onclick="ajVal('inpLimParede', 0.5, 5, 30, false)">+0.5</button>
        <button onclick="ajVal('inpLimParede', 2, 5, 30, false)">+2</button>
      </div>


      <div>Distancia Alinhar Frente (cm):</div>
      <div class="linha">
        <button onclick="ajVal('inpAlvoFrente', -1, 2, 25, false)">-1</button>
        <button onclick="ajVal('inpAlvoFrente', -0.5, 2, 25, false)">-0.5</button>
        <input type="number" step="0.5" id="inpAlvoFrente" value="6.0" onchange="salvarCfg()">
        <button onclick="ajVal('inpAlvoFrente', 0.5, 2, 25, false)">+0.5</button>
        <button onclick="ajVal('inpAlvoFrente', 1, 2, 25, false)">+1</button>
      </div>


      <div>Pulsos por Celula:</div>
      <div class="linha">
        <button onclick="ajVal('inpPulsos', -50, 50, 5000, true)">-50</button>
        <button onclick="ajVal('inpPulsos', -10, 50, 5000, true)">-10</button>
        <input type="number" step="10" id="inpPulsos" value="200" onchange="salvarCfg()">
        <button onclick="ajVal('inpPulsos', 10, 50, 5000, true)">+10</button>
        <button onclick="ajVal('inpPulsos', 50, 50, 5000, true)">+50</button>
      </div>


      <hr>
      <strong>Testes Isolados</strong>
      <div class="row">
        <button onclick="cmd('forcar_dir')">Girar +90 (Dir)</button>
        <button onclick="cmd('forcar_esq')">Girar -90 (Esq)</button>
        <button onclick="cmd('forcar_frente')">Andar 1 Celula</button>
        <button onclick="cmd('forcar_alinhar')">Alinhar 6cm</button>
      </div>
    </div>
  </div>


  <script>
    const canvas = document.getElementById('mazeCanvas');
    const ctx = canvas.getContext('2d');
    const N = 8;
    const tamCel = canvas.width / N;


    function cmd(acao) {
      if (acao === 'autonomo') document.getElementById('chkDebug').checked = false;
      fetch('/acao?c=' + acao).catch(()=>{});
    }


    function ajVal(id, delta, minV, maxV, inteiro) {
      let el = document.getElementById(id);
      let v = parseFloat(el.value || 0) + delta;
      v = Math.max(minV, Math.min(maxV, v));
      el.value = inteiro ? Math.round(v) : v.toFixed(1);
      salvarCfg();
    }


    function salvarCfg() {
      let p   = document.getElementById('inpPulsos').value;
      let lp  = document.getElementById('inpLimParede').value;
      let af  = document.getElementById('inpAlvoFrente').value;
      let vg  = document.getElementById('inpVelGiro').value;
      let vgm = document.getElementById('inpVelGiroMin').value;
      let dbg = document.getElementById('chkDebug').checked ? 1 : 0;
      let ali = document.getElementById('chkAlinhar').checked ? 1 : 0;
      let air = document.getElementById('chkAirbag').checked ? 1 : 0;
      fetch(`/config?pulsos=p&lim={lp}&frente=af&vg={vg}&vgm=vgm&debug={dbg}&alinhar=ali&airbag={air}`).catch(()=>{});
    }


    canvas.addEventListener('click', (e) => {
      const rect = canvas.getBoundingClientRect();
      const cx = Math.floor((e.clientX - rect.left) / tamCel);
      const cy = N - 1 - Math.floor((e.clientY - rect.top) / tamCel);
      if (cx >= 0 && cx < N && cy >= 0 && cy < N) {
        fetch(`/config?ax=cx&ay={cy}`).catch(()=>{});
      }
    });


    function atualizarCardToF(idCard, idVal, idSt, dist, limParede) {
      let card = document.getElementById(idCard);
      let valEl = document.getElementById(idVal);
      let stEl = document.getElementById(idSt);


      valEl.innerText = dist >= 0 ? dist.toFixed(1) + ' cm' : '---';
      if (dist > 0 && dist < limParede) {
        card.className = 'card parede';
        stEl.innerText = 'PAREDE';
      } else {
        card.className = 'card livre';
        stEl.innerText = 'LIVRE';
      }
    }


    function desenharLabirinto(d) {
      ctx.clearRect(0, 0, canvas.width, canvas.height);


      for (let x = 0; x < N; x++) {
        for (let y = 0; y < N; y++) {
          let px = x * tamCel;
          let py = (N - 1 - y) * tamCel;
          let idx = (x * N + y) * 2;
          let wConf = parseInt(d.paredes.substr(idx, 2), 16);
          let custo = parseInt(d.custos.substr(idx, 2), 16);
          let vis   = d.visitado.charAt(x * N + y) === '1';


          if (vis) {
            ctx.fillStyle = '#e5f0ff';
            ctx.fillRect(px, py, tamCel, tamCel);
          }
          if (x === d.ax && y === d.ay) {
            ctx.fillStyle = '#c8f7c5';
            ctx.fillRect(px, py, tamCel, tamCel);
          }
          if (x === d.px && y === d.py && d.estado === 'AGUARDANDO_AUTORIZACAO') {
            ctx.fillStyle = '#fff3b0';
            ctx.fillRect(px, py, tamCel, tamCel);
          }


          ctx.strokeStyle = '#ddd';
          ctx.lineWidth = 1;
          ctx.strokeRect(px, py, tamCel, tamCel);


          ctx.fillStyle = '#555';
          ctx.font = '12px sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText(custo < 250 ? custo : '-', px + tamCel/2, py + tamCel/2 + 4);


          ctx.strokeStyle = '#000';
          ctx.lineWidth = 3;
          ctx.beginPath();
          if (wConf & 1) { ctx.moveTo(px, py); ctx.lineTo(px + tamCel, py); }
          if (wConf & 2) { ctx.moveTo(px + tamCel, py); ctx.lineTo(px + tamCel, py + tamCel); }
          if (wConf & 4) { ctx.moveTo(px, py + tamCel); ctx.lineTo(px + tamCel, py + tamCel); }
          if (wConf & 8) { ctx.moveTo(px, py); ctx.lineTo(px, py + tamCel); }
          ctx.stroke();
        }
      }


      let rx = d.x * tamCel + tamCel / 2;
      let ry = (N - 1 - d.y) * tamCel + tamCel / 2;
      ctx.save();
      ctx.translate(rx, ry);
      ctx.rotate((d.yaw - 90) * Math.PI / 180.0);
      ctx.fillStyle = '#c00';
      ctx.beginPath();
      ctx.moveTo(12, 0); ctx.lineTo(-9, 8); ctx.lineTo(-9, -8);
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }


    setInterval(() => {
      fetch('/status').then(r => r.json()).then(d => {
        document.getElementById('txtEstado').innerText = 'ESTADO: ' + d.estado;
        document.getElementById('txtIntencao').innerText = d.intencao;


        document.getElementById('btnIniCima').className = (d.dirIni === 0 ? 'ativo' : '');
        document.getElementById('btnIniDir').className  = (d.dirIni === 1 ? 'ativo' : '');


        atualizarCardToF('cardEsq', 'vEsq', 'stEsq', d.te, d.limP);
        atualizarCardToF('cardFrente', 'vFrente', 'stFrente', d.tf, d.limP);
        atualizarCardToF('cardDir', 'vDir', 'stDir', d.td, d.limP);


        document.getElementById('vYaw').innerText = d.yaw.toFixed(1) + ' (' + d.alvoYaw.toFixed(0) + ') | ' + d.acc.toFixed(2);
        document.getElementById('vPulsosPasso').innerText = d.andado + ' / ' + d.metaPulsos;
        document.getElementById('vCelula').innerText = `(d.x,{d.y}) -> (d.ax,{d.ay})`;
        desenharLabirinto(d);
      }).catch(()=>{});
    }, 100);
  </script>
</body>
</html>
)rawliteral";


// --- ROTAS WEB ---
void setupRotas() {
  server.on("/", []() { server.send(200, "text/html", PAGINA_HTML); });


  server.on("/acao", []() {
    String c = server.arg("c");
    if (c == "inicio_cima") {
      definirInicioEResetar(0, true);
    } else if (c == "inicio_dir") {
      definirInicioEResetar(1, true);
    } else if (c == "analisar") {
      testeIsoladoAtivo = false;
      resetarFiltrosToF();
      tempoInicioEstado = millis();
      estadoAtual = ESTABILIZANDO_LEITURA;
    } else if (c == "autonomo") {
      modoDebug = false;
      testeIsoladoAtivo = false;
      textoIntencao = "MODO AUTONOMO ATIVADO.";
      if (estadoAtual == AGUARDANDO_AUTORIZACAO) {
        dispararMovimentoPlanejado();
      } else if (estadoAtual == PARADO) {
        resetarFiltrosToF();
        tempoInicioEstado = millis();
        estadoAtual = ESTABILIZANDO_LEITURA;
      }
    } else if (c == "autorizar") {
      testeIsoladoAtivo = false;
      if (estadoAtual == AGUARDANDO_AUTORIZACAO) {
        dispararMovimentoPlanejado();
      } else if (estadoAtual == PARADO) {
        resetarFiltrosToF();
        tempoInicioEstado = millis();
        estadoAtual = ESTABILIZANDO_LEITURA;
      }
    } else if (c == "parar") {
      estadoAtual = PARADO;
      testeIsoladoAtivo = false;
      moverMotores(0, 0);
      textoIntencao = "Parado manualmente.";
    } else if (c == "reset") {
      definirInicioEResetar(direcaoInicialEscolhida, false);
    } else if (c == "forcar_frente") {
      float angulosCardeais[4] = {0.0, 90.0, 180.0, -90.0};
      alvoYaw = angulosCardeais[direcaoRobo];
      testeIsoladoAtivo = true;
      iniciarAvancoCelula(true);
    } else if (c == "forcar_alinhar") {
      testeIsoladoAtivo = true;
      tempoInicioEstado = millis();
      contadorEstabilidade = 0;
      estadoAtual = ALINHANDO_FRENTE_POS_AVANCO;
    } else if (c == "forcar_dir") {
      testeIsoladoAtivo = true;
      iniciarGiroParaDirecao((direcaoRobo + 1) % 4, false, false);
    } else if (c == "forcar_esq") {
      testeIsoladoAtivo = true;
      iniciarGiroParaDirecao((direcaoRobo + 3) % 4, false, false);
    }
    server.send(200, "text/plain", "OK");
  });


  server.on("/config", []() {
    if (server.hasArg("pulsos")) {
      pulsosPorCelula = constrain(server.arg("pulsos").toInt(), 50, 5000);
    }
    if (server.hasArg("lim")) {
      limiteParedeCm = constrain(server.arg("lim").toFloat(), 4.0, 30.0);
    }
    if (server.hasArg("frente")) {
      alvoFrenteGiroCm = constrain(server.arg("frente").toFloat(), 2.0, 30.0);
    }
    if (server.hasArg("vg")) {
      velGiroMax = constrain(server.arg("vg").toInt(), 60, 220);
    }
    if (server.hasArg("vgm")) {
      velGiroMin = constrain(server.arg("vgm").toInt(), 50, 130);
    }
    if (server.hasArg("debug")) {
      modoDebug = (server.arg("debug").toInt() == 1);
    }
    if (server.hasArg("alinhar")) {
      usarAlinhamentoFrente = (server.arg("alinhar").toInt() == 1);
    }
    if (server.hasArg("airbag")) {
      usarAirbagLateral = (server.arg("airbag").toInt() == 1);
    }
    if (server.hasArg("ax") && server.hasArg("ay")) {
      alvoMazeX = constrain(server.arg("ax").toInt(), 0, TAM_MAZE - 1);
      alvoMazeY = constrain(server.arg("ay").toInt(), 0, TAM_MAZE - 1);
      recalcularCustosFloodFill();
    }
    if (estadoAtual == AGUARDANDO_AUTORIZACAO) {
      analisarCelulaEDecidir();
    }
    server.send(200, "text/plain", "OK");
  });


  server.on("/status", []() {
    const char* nomesEst[] = {
      "PARADO", "LENDO_SENSORES", "AGUARDANDO_AUTORIZACAO",
      "ALINHANDO_FRENTE_PRE_GIRO", "GIRANDO", "ESTABILIZANDO_GIRO",
      "AVANCANDO", "QUINA_RECUANDO_E_CORRIGINDO", "ALINHANDO_FRENTE_FINAL"
    };
    String hexParedes = "", hexCustos = "", strVisitado = "";
    char buf[4];
    for (int x = 0; x < TAM_MAZE; x++) {
      for (int y = 0; y < TAM_MAZE; y++) {
        snprintf(buf, sizeof(buf), "%02X", paredes[x][y]); hexParedes += buf;
        snprintf(buf, sizeof(buf), "%02X", custos[x][y]);  hexCustos += buf;
        strVisitado += (visitado[x][y] ? '1' : '0');
      }
    }


    long andado = ((pulsosEsq + pulsosDir) / 2) - refEncoderCentroCelula;
    if (estadoAtual != AVANCANDO && !passoEmAndamento) andado = 0;


    String json = "{";
    json += "\"estado\":\"" + String(nomesEst[estadoAtual]) + "\",";
    json += "\"intencao\":\"" + textoIntencao + "\",";
    json += "\"dirIni\":" + String(direcaoInicialEscolhida) + ",";
    json += "\"x\":" + String(posX) + ",\"y\":" + String(posY) + ",";
    json += "\"px\":" + String(proxXPlanejado) + ",\"py\":" + String(proxYPlanejado) + ",";
    json += "\"ax\":" + String(alvoMazeX) + ",\"ay\":" + String(alvoMazeY) + ",";
    json += "\"yaw\":" + String(yawAtual, 1) + ",\"alvoYaw\":" + String(alvoYaw, 1) + ",";
    json += "\"acc\":" + String(accelPicoPasso, 2) + ",";
    json += "\"tf\":" + String(distFrente, 1) + ",\"te\":" + String(distEsq, 1) + ",\"td\":" + String(distDir, 1) + ",";
    json += "\"limP\":" + String(limiteParedeCm, 1) + ",";
    json += "\"andado\":" + String(andado) + ",\"metaPulsos\":" + String(pulsosPorCelula) + ",";
    json += "\"paredes\":\"" + hexParedes + "\",\"custos\":\"" + hexCustos + "\",\"visitado\":\"" + strVisitado + "\"";
    json += "}";


    server.send(200, "application/json", json);
  });


  server.begin();
}


void setup() {
  Serial.begin(115200);


  // Ponte H (pinos 4, 5, 6, 7)
  ledcAttach(IN1_ESQ, 1000, 8); ledcAttach(IN2_ESQ, 1000, 8);
  ledcAttach(IN3_DIR, 1000, 8); ledcAttach(IN4_DIR, 1000, 8);
  moverMotores(0, 0);


  // Encoders (pinos 15, 16, 17, 18)
  pinMode(ENC_ESQ_C1, INPUT_PULLUP); pinMode(ENC_ESQ_C2, INPUT_PULLUP);
  pinMode(ENC_DIR_C1, INPUT_PULLUP); pinMode(ENC_DIR_C2, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(ENC_ESQ_C1), lerEncoderEsq, RISING);
  attachInterrupt(digitalPinToInterrupt(ENC_DIR_C1), lerEncoderDir, RISING);


  // --- BNO055 NO WIRE1 (PINOS 13/14, 100kHz + TIMEOUT E FALLBACK DE CRISTAL) ---
  Wire1.begin(BNO_SDA, BNO_SCL);
  Wire1.setClock(100000);
  Wire1.setTimeOut(100);
  delay(100);


  if (bno28.begin(OPERATION_MODE_IMUPLUS)) {
    bno = &bno28; okBNO = true;
  } else if (bno29.begin(OPERATION_MODE_IMUPLUS)) {
    bno = &bno29; okBNO = true;
  }


  if (okBNO) {
    delay(100);
    bno->setExtCrystalUse(true);
    delay(200);


    // Se o cristal externo travar ou falhar, volta automaticamente p/ oscilador interno
    uint8_t st = 0, selfT = 0, err = 0;
    bno->getSystemStatus(&st, &selfT, &err);
    if (err != 0 || bno->getMode() != OPERATION_MODE_IMUPLUS) {
      bno->setExtCrystalUse(false);
      delay(100);
      bno->setMode(OPERATION_MODE_IMUPLUS);
      delay(100);
    }


    sensors_event_t ev;
    bno->getEvent(&ev);
    yawBruto = ev.orientation.x;
    yawInicial = yawBruto;
  }


  // --- 3x TOF200C NO WIRE (PINOS 8/9, XSHUT 10/11/12, MODO CONTINUO RAPIDO 20ms) ---
  Wire.begin(TOF_SDA, TOF_SCL);
  Wire.setClock(400000);
  pinMode(XSHUT_ESQ, OUTPUT);
  pinMode(XSHUT_FRENTE, OUTPUT);
  pinMode(XSHUT_DIR, OUTPUT);
  digitalWrite(XSHUT_ESQ, LOW);
  digitalWrite(XSHUT_FRENTE, LOW);
  digitalWrite(XSHUT_DIR, LOW);
  delay(15);


  digitalWrite(XSHUT_ESQ, HIGH);    delay(15); okEsq    = tofEsq.begin(0x30);
  digitalWrite(XSHUT_FRENTE, HIGH); delay(15); okFrente = tofFrente.begin(0x31);
  digitalWrite(XSHUT_DIR, HIGH);    delay(15); okDir    = tofDir.begin(0x32);


  if (okEsq) {
    tofEsq.configSensor(Adafruit_VL53L0X::VL53L0X_SENSE_HIGH_SPEED);
    tofEsq.setMeasurementTimingBudgetMicroSeconds(20000);
    tofEsq.startRangeContinuous(24);
  }
  if (okFrente) {
    tofFrente.configSensor(Adafruit_VL53L0X::VL53L0X_SENSE_HIGH_SPEED);
    tofFrente.setMeasurementTimingBudgetMicroSeconds(20000);
    tofFrente.startRangeContinuous(24);
  }
  if (okDir) {
    tofDir.configSensor(Adafruit_VL53L0X::VL53L0X_SENSE_HIGH_SPEED);
    tofDir.setMeasurementTimingBudgetMicroSeconds(20000);
    tofDir.startRangeContinuous(24);
  }
  okToFs = (okEsq && okFrente && okDir);


  definirInicioEResetar(0, false);


  WiFi.softAP(ssid, password);
  setupRotas();


  xTaskCreatePinnedToCore(taskSensores, "TaskSensores", 4096, NULL, 1, NULL, 0);
  if (okToFs && okBNO) rgbLedWrite(RGB_PIN, 0, 50, 0);
  else rgbLedWrite(RGB_PIN, 50, 30, 0);
}


unsigned long ultimoTick = 0;
void loop() {
  server.handleClient();


  if (millis() - ultimoTick >= 10) {
    ultimoTick = millis();


    if (estadoAtual == ESTABILIZANDO_LEITURA) {
      moverMotores(0, 0);
      if ((leiturasFrescasParado >= 2 && millis() - tempoInicioEstado >= 350) ||
          (millis() - tempoInicioEstado >= 650)) {
        analisarCelulaEDecidir();
      }
    } else {
      atualizarFisica();
    }
  }
}

