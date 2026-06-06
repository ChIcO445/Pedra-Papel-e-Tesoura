# Pedra-Papel-e-Tesoura
Irá se tratar de um jogo de Pedra, Papel e tesoura contra o computador
# ============================================
# PEDRA, PAPEL E TESOURA - RASPBERRY PI
# ============================================
# Componentes:
# - Raspberry Pi
# - Protoboard
# - 3 botões
# - 3 LEDs
# - 1 buzzer
# - Resistores
#
# BOTÕES:
# Pedra  -> GPIO 17
# Papel  -> GPIO 27
# Tesoura-> GPIO 22
#
# LEDs:
# Verde   -> Vitória
# Amarelo -> Empate
# Vermelho-> Derrota
#
# Buzzer:
# GPIO 18
#
# ============================================

import RPi.GPIO as GPIO
import random
import time

GPIO.setmode(GPIO.BCM)

# -------------------------
# PINOS DOS BOTÕES
# -------------------------
botao_pedra = 17
botao_papel = 27
botao_tesoura = 22

# -------------------------
# PINOS DOS LEDs
# -------------------------
led_verde = 23
led_amarelo = 24
led_vermelho = 25

# -------------------------
# BUZZER
# -------------------------
buzzer = 18

# -------------------------
# CONFIGURAÇÃO DOS PINOS E EVENTOS
# -------------------------

# Botões como entrada
GPIO.setup(botao_pedra, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
GPIO.setup(botao_papel, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
GPIO.setup(botao_tesoura, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)

# LEDs como saída
GPIO.setup(led_verde, GPIO.OUT)
GPIO.setup(led_amarelo, GPIO.OUT)
GPIO.setup(led_vermelho, GPIO.OUT)

# Buzzer como saída
GPIO.setup(buzzer, GPIO.OUT)

# Adiciona "olheiros" (Event Detect) para monitorar cliques rápidos.
# RISING significa que ele detecta o momento exato em que o botão é pressionado.
# bouncetime=500 evita "cliques duplos" causados pela mola do botão (bounce mecânico).
GPIO.add_event_detect(botao_pedra, GPIO.RISING, bouncetime=500)
GPIO.add_event_detect(botao_papel, GPIO.RISING, bouncetime=500)
GPIO.add_event_detect(botao_tesoura, GPIO.RISING, bouncetime=500)

# -------------------------
# FUNÇÕES
# -------------------------

def desligar_leds():
    GPIO.output(led_verde, False)
    GPIO.output(led_amarelo, False)
    GPIO.output(led_vermelho, False)

def tocar_buzzer(tempo):
    GPIO.output(buzzer, True)
    time.sleep(tempo)
    GPIO.output(buzzer, False)

def limpar_cliques_acumulados():
    # Consome qualquer clique acidental que o jogador tenha feito 
    # enquanto as luzes ainda estavam piscando ou o jogo processando
    GPIO.event_detected(botao_pedra)
    GPIO.event_detected(botao_papel)
    GPIO.event_detected(botao_tesoura)

def resultado(jogador):
    escolhas = ["pedra", "papel", "tesoura"]
    computador = random.choice(escolhas)

    print(f"\nVocê escolheu: {jogador}")
    print(f"Computador escolheu: {computador}")

    desligar_leds()

    # EMPATE
    if jogador == computador:
        print("EMPATE!")
        GPIO.output(led_amarelo, True)
        tocar_buzzer(0.2)

    # VITÓRIA
    elif (
        (jogador == "pedra" and computador == "tesoura") or
        (jogador == "papel" and computador == "pedra") or
        (jogador == "tesoura" and computador == "papel")
    ):
        print("VOCÊ GANHOU!")
        GPIO.output(led_verde, True)

        # buzzer feliz
        tocar_buzzer(0.1)
        time.sleep(0.1)
        tocar_buzzer(0.1)

    # DERROTA
    else:
        print("VOCÊ PERDEU!")
        GPIO.output(led_vermelho, True)

        # buzzer triste
        tocar_buzzer(0.5)

    time.sleep(2)
    desligar_leds()
    
    # Limpa o "buffer" de botões para esperar uma nova jogada limpa
    limpar_cliques_acumulados()
    print("\nAguardando jogador...\n")

# ============================================
# LOOP PRINCIPAL
# ============================================

print("=== PEDRA PAPEL TESOURA ===")
print("Aguardando jogador...\n")

try:
    while True:
        # Agora usamos GPIO.event_detected em vez de GPIO.input.
        # Ele retorna True se houve QUALQUER clique desde a última vez que foi checado.
        
        # PEDRA
        if GPIO.event_detected(botao_pedra):
            resultado("pedra")

        # PAPEL
        elif GPIO.event_detected(botao_papel):
            resultado("papel")

        # TESOURA
        elif GPIO.event_detected(botao_tesoura):
            resultado("tesoura")
            
        # Pequena pausa apenas para o loop não consumir 100% do processador do Raspberry Pi
        time.sleep(0.05)

except KeyboardInterrupt:
    print("\nPrograma encerrado")

finally:
    GPIO.cleanup()