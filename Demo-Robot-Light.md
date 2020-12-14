***

# Indice

## 1. [Cosa bisogna portare](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Light#cosa-bisogna-portare)

## 2. [Check dopo trasporto](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Light#check-dopo-trasporto)

### 2.1. [Hardware](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Light#hardware)

### 2.2. [Configurazione PC e funzionalità di base](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Light#configurazione-pc-e-funzionalit%C3%A0-di-base)

## 3. [Montaggio](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Light#montaggio)

## 4. [Start the Demo!](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Light#start-the-demo)

***

# Cosa bisogna portare

* Lenovo Legion

* Monitor + Cavo HDMI lungo

* Mouse e Tastiera Wireless

* Caricabatterie Robot Light (29,2 V, 10 A)

* Multimetro

* Set Brugole (almeno fino a M8)

* Set di chiavi inglesi / Set con cricchetti + Inserti (almeno fino a M8) 

***

# Check dopo trasporto

***

## Hardware

Da eseguire appena arrivati sul posto, senza la copertura:

### 1. Power ON

Tirare su l'interruttore generale.

### 2. Check Microcontroller

Verificare che il micro stia funzionando: led rosso grande acceso, 3 led piccoli (RGB) lampeggianti, porta ethernet che blinka.

### 3. Check Power

Verificare con il multimetro che alle morsettiere arrivino 5 V, 12 V e 24 V.

### 4. Check Drivers

Sfungare e controllare che i driver siano accesi (luce verde fissa). Rifungare

***

## Configurazione PC e funzionalità di base

### 1. Collegare ricevitore per mouse e tastiera wireless.

### 2. Collegare monitor (cavo HDMI)

### 3. Ethernet Connection Settings

Controllare connessioni. La Wired Connection dovrebbe essere in funzione. Verificare che la configurazione (Manual) sia la seguente:

> IP: 192.168.0.100

> Subnet Mask: 255.255.192.0

> Gateway: 192.168.0.1


### 4. Wifi Connection Settings (TBD)

Controllare connessioni. La Wifi Connection dovrebbe essere in funzione. Verificare che la configurazione (Manual) sia la seguente:

> IP: 192.168.0.100

> Subnet Mask: 255.255.192.0

> Gateway: 192.168.0.1

### 5. bashrc (TBD)

Verificare che il file .bashrc (percorso: home/.bashrc) sia configurato correttamente. Ci dovranno essere le due righe:

`export ROS_MASTER_URI=http://192.168.0.100:11311`

`export ROS_IP=192.168.0.100`

### 6. Collegare Joystick wireless

Collegare il ricevitore per il joystick wireless a una porta USB. Accendere il joystick (tasto centrale).

### 7. Lanciare il robot

Aprire terminale (ctrl + alt + t) e digitare:

`$ roslaunch state_machine sm_startup.launch use_local_joy:=true`

Si dovrebbe vedere a terminale che il robot è in stato **"Disabled"**

### 8. Provare le funzionalità di base.

> **Tasto L1**: Abilita / Disabilita il robot

> **Tasto R1**: Modifica la modalità di guida del robot abilitato. La sequenza di modifica è: **Joystick** (manuale) --> **Supervised** (manuale con supervisione del lidar) --> **Auto** (automatico, ancora non attivo). Verificare che l'output del terminale sia coerente.

> **Tasto Y / Triangle**: accende / spegne le **lampade**. Se il robot è in stato Disabled non funziona.

> **Levetta sinistra**: Movimento di **traslazione forward/back** del robot (in stato Joystick, asse up/down).

> **Levetta destra**: Movimento di **rotazione in place** del robot (in stato Joystick, asse left/right).

**NB**: _Se a terminale ci fossero errori (scritte ROSSE) chiamatemi_

Verificato che tutto funzioni, abbattere il processo a terminale (ctrl + C), chiudere tutto e spegnere il PC. Spegnere il robot dall'interruttore generale. Scollegare il ricevitore del joystick wireless.

***

# Montaggio

Max dovrebbe sapere come montarlo ;)

***

# Start the demo!

***

Accendere il PC Lenovo Legion ed eseguire queste operazioni:

### 1. Connettersi alla rete: (TBD)

Settare l'indirizzo IP della wifi connection (Manual):

> IP: 192.168.0.120

> Subnet Mask: 255.255.192.0

> Gateway: 192.168.0.1

### 2. Pingare robot (TBD)

`$ ping 192.168.0.100`

### 3. bashrc (TBD)

Aprire il file .bashrc nel percorso "./home/" (aprire esplora risorse ed è lì. Se non lo si vede premere ctrl + H). Assicurarsi che in fondo ci siano le due righe:

`export ROS_MASTER_URI=http://192.168.0.100:11311`

`export ROS_IP=192.168.0.120`

### 4. Start Robot Code via ssh

Aprire il terminale e dividerlo in almeno 2 finestre. In una finestra, eseguire:

`$ ssh xavier@192.168.0.100`

Mettere la password. Eseguire

`$ roslaunch state_machine sm_startup.launch`

_NB: qui saranno mostrati i cambi di stato del robot ogniqualvolta lo si modifichi con il joystick._

### 5. Start Remote PC Code

**Collegare il Joystick wired USB.** Nell'altro terminale, eseguire:

`$ roslaunch lighteleop starteleop.launch`

Dovrebbe apparire la finestra di rviz con lo streaming camera, e la finestra con il modello del robot e i punti visti dal lidar.
