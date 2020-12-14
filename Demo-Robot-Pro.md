# Check dopo trasporto

***

## Hardware ##

Da eseguire appena arrivati sul posto:

1. Utilizzare il minijumper per cortocircuitare i cavi del fungo: collegare il minijumper al connettore del fungo.

2. Accendere interruttore generale.

3. Verificare che il Router sia acceso (vari led bianchi + led arancione in corrispondenza del cavo ethernet bianco che va al microcontrollore).

4. Accendere il PC (pulsante sotto l'interruttore generale). Verificare che i led della GPU si accendano e che la ventola del processore stia girando.

5. Verificare che il micro stia funzionando: led rosso grande lampeggiante, 3 led piccoli (RGB) lampeggianti, porta ethernet che blinka.

6. Verificare con il multimetro che alle morsettiere arrivino 12 V e 24 V.

7. Controllare che i driver siano accesi (luce verde fissa).


***

## Configurazione PC ##

1. Collegare ricevitore per mouse e tastiera wireless.

2. Controllare connessioni. La Wired Connection dovrebbe essere in funzione. Verificare che la configurazione sia la seguente:

> IP: 192.168.0.100

> Subnet Mask: 255.255.192.0

> Gateway: 192.168.0.1

3. Verificare che il file .bashrc (percorso: home/.bashrc) sia configurato correttamente. Ci dovranno essere le due righe:

`export ROS_MASTER_URI=http://192.168.0.100:11311`

`export ROS_IP=192.168.0.100`

4. Collegare il ricevitore per il joystick bluetooth a una porta USB. Accendere il joystick (tasto centrale).

5. Aprire terminale (ctrl + alt + t) e digitare:

`$ roslaunch state_machine sm_startup.launch use_local_joy:=true`

Si dovrebbe vedere a terminale che il robot è in stato **"Disabled"**

6. Provare le funzionalità di base:

> **Tasto L1**: Abilita / Disabilita il robot

> **Tasto R1**: Modifica la modalità di guida del robot abilitato da **Joystick** (manuale) ad **Auto** (automatico) e viceversa. Verificare che l'output del terminale sia coerente.

> **Tasto Y / Triangle**: accende / spegne le **lampade**. Se il robot è in stato Disabled non funziona.

> **Levetta sinistra**: Movimento di **traslazione** del robot (in stato Joystick).

> **Levetta destra**: Movimento di **rotazione in place** del robot (in stato Joystick, asse left/right).

7. Verificato che tutto funzioni, abbattere il terminale (ctrl + C) e spegnere il PC. Spegnere il robot dall'interruttore generale.

***

# Montaggio
