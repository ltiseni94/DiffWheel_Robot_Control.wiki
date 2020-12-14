***

# Indice

## 1. [Cosa bisogna portare](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#cosa-bisogna-portare)

## 2. [Check dopo trasporto](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#check-dopo-trasporto)

### 2.1. [Hardware](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#21-hardware)

### 2.2. [Configurazione PC e funzionalità di base](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#22-configurazione-pc-e-funzionalit%C3%A0-di-base)

## 3. [Montaggio](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#montaggio)

### 3.1. [Lampade](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#31-lampade)

### 3.2. [Copertura](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#32-copertura)

## 4. [Start the Demo!](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#start-the-demo)

### 4.1. [Preliminary Checks](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#41-preliminary-checks)

### 4.2. [Robot Code](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#42-robot-code)

### 4.3. [Remote PC Code (Lenovo Legion)](https://github.com/ltiseni94/DiffWheel_Robot_Control/wiki/Demo-Robot-Pro#43-remote-pc-code-lenovo-legion)

***

# 1. Cosa bisogna portare

* Lenovo Legion

* Monitor + Cavo HDMI lungo

* Mouse e Tastiera Wireless

* Caricabatterie Robot Pro (29,2 V, 20 A)

* Multimetro

* Set Brugole (almeno fino a M8)

* Set di chiavi inglesi / Set con cricchetti + Inserti (almeno fino a M8) 

***

# 2. Check dopo trasporto

***

## 2.1. Hardware

Da eseguire appena arrivati sul posto:

### 2.1.1. Connect minijumper 

Utilizzare il minijumper per cortocircuitare i cavi del fungo: collegare il minijumper al connettore del fungo.

### 2.1.2. Power ON

Tirare su l'interruttore generale.

### 2.1.3. Check Power

Verificare con il multimetro che alle morsettiere arrivino 12 V e 24 V.

### 2.1.4. Check Router

Verificare che il Router sia acceso (vari led bianchi + led arancione/bianco in corrispondenza del cavo ethernet bianco che va al microcontrollore). Il cavo di alimentazione è difettoso, fare attenzione.

### 2.1.5. Accendere il PC 

Pigiare il pulsante grigio sotto l'interruttore generale. Verificare che i led della GPU si accendano e che la ventola del processore stia girando.

### 2.1.6. Check Microcontroller

Verificare che il micro stia funzionando: led rosso grande acceso, 3 led piccoli (RGB) lampeggianti, porta ethernet che blinka.

### 2.1.7. Check Drivers

Controllare che i driver siano accesi (luce verde fissa).

***

## 2.2. Configurazione PC e funzionalità di base

### 2.2.1. Collegare periferiche

Collegare ricevitore di mouse e tastiera wireless. Se si preferisce, collegare monitor HDMI. La porta HDMI è penzolante vicino all'interruttore generale.

### 2.2.2. Ethernet Connection

Controllare connessioni. La Wired Connection dovrebbe essere in funzione. Verificare che la configurazione (Manual) sia la seguente:

> IP: 192.168.0.100

> Subnet Mask: 255.255.192.0

> Gateway: 192.168.0.1

### 2.2.3. bashrc

Verificare che il file .bashrc (percorso: home/.bashrc) sia configurato correttamente. Ci dovranno essere le due righe:

`export ROS_MASTER_URI=http://192.168.0.100:11311`

`export ROS_IP=192.168.0.100`

### 2.2.4. Collegare Joystick wireless

Collegare il ricevitore per il joystick bluetooth a una porta USB. Accendere il joystick (tasto centrale). Mode Input X (vedi retro joystick).

### 2.2.5. Lanciare il robot

Aprire terminale (ctrl + alt + T) e digitare:

`$ roslaunch state_machine sm_startup.launch use_local_joy:=true`

Si dovrebbe vedere a terminale che il robot è in stato **"Disabled"**

### 2.2.6. Provare le funzionalità di base.

> **Tasto L1**: Abilita / Disabilita il robot

> **Tasto R1**: Modifica la modalità di guida del robot abilitato da **Joystick** (manuale) ad **Auto** (automatico) e viceversa. Verificare che l'output del terminale sia coerente.

> **Tasto Y / Triangle**: accende / spegne le **lampade**. Se il robot è in stato Disabled non funziona.

> **Levetta sinistra**: Movimento di **traslazione** del robot (in stato Joystick).

> **Levetta destra**: Movimento di **rotazione in place** del robot (in stato Joystick, asse left/right).

**NB**: _Se a terminale ci fossero errori sul Joystick (scritte ROSSE) chiamatemi_

### 2.2.7. Spegnere

Verificato che tutto funzioni, abbattere il processo a terminale (ctrl + C), chiudere tutto e spegnere il PC. Spegnere il robot dall'interruttore generale. **Scollegare ricevitore joystick wireless**

***

# 3. Montaggio

***

## 3.1. Lampade

### 3.1.1. Rimuovere il minijumper

Rimuovere il minijumper dal connettore del fungo.

### 3.1.2. Posizionamento cavi camere

Assicurarsi che i cavi USB-C delle camere siano uno davanti e uno dietro, con sufficiente capacità di movimento.

### 3.1.3. Verso Lampade

Verificare il verso di montaggio delle lampade. L'inverter NON deve stare sopra il computer.

### 3.1.4. Controllare cavi schiacciati

Controllare che non ci siano cavi che rimarrebbero schiacciati tra Bosch e Drivers.

### 3.1.5. Controllare verso uscita switch lampade

Prima di incastrare i Bosch: assicurarsi che lo switch manuale delle lampade (tondo, nero) esca da sotto le lampade verso il lato del pannello principale (dove è presente l'interruttore generale). 

### 3.1.6. Collegamenti elettrici

Prima di incastrare i Bosch avvicinare le lampade (inziando a sollevarle se necessario) ed effettuare i collegamenti elettrici:

* Connettore potenza inverter.

* Connettore del relay.

Per non confondere i connettori, controllare che i termoretraibili usati siano identici. Ce ne sono 4:

> 1. Celeste

> 2. Giallo/Verde

> 3. Giallo/Verde + Celeste

> 4. Nero

### 3.1.7. Montare Angolari

Incastrare i profilati Bosch al telaio e montare i 4 angolari: appuntare a mano il dado nella vite a T. 

_NB: Assicurarsi che il dado sia abbastanza lontano dal profilato così da poter utilizzare il cricchetto con inserto 13 per serrare bene._

### 3.1.8. Check Switch Lampade

Controllare che lo switch lampade sia circa vicino all'interruttore generale, a penzoloni.

***

## 3.2. Copertura

### 3.2.1. Sollevare la cover 
Sollevare la cover e farla passare attraverso la piastra superiore delle lampade. Basta inclinare.

### 3.2.2. Collegamenti

Far scendere un po' la cover in modo che si possano fare i collegamenti rimasti:

* 2 x Camere

* 2 x Connettori fungo

### 3.2.3. Posizionare la cover

Far scendere la cover fino a che non tocca. Attenzione, potrebbe incastrarsi sui distanziali in basso.

### 3.2.4. Collegare le viti M8 ai distanziali.

Se la quarta vite non si riesce a collegare non importa.

***

# 4. Start the demo!

***

## 4.1. Preliminary Checks

### 4.1.1. Power ON

### 4.1.2. Check Fungo

Il fungo dovrebbe avere un led rosso acceso. Verificare che fungando / sfungando non si spenga il PC.

_NB: Se si spegne il PC, proseguire la demo con robot sfungato. Si potrà azionare il fungo ma in quel caso bisognerà poi rilanciare tutti i processi sul pc a bordo del robot._

### 4.1.3. Check Ethernet

Ricontrollare che la rete sia connessa dai settings di Ubuntu perché il cavo di alimentazione router è difettoso.

### 4.1.4. Ping MCU

Aprire terminale (ctrl + alt + T) e digitare:

`$ ping 192.168.0.10`

_NB: Se non funziona chiamare._

***

## 4.2. Robot Code

### 4.2.1. Aprire terminale

Aprire il terminale e preparare 5 finestre. Se siete in Terminator basta fare right click e premere "split horizontally" o "split vertically" per dividere un terminale in due terminali.

### 4.2.2. Roslaunch

Eseguire i launch files in quest'ordine, uno su ciascun terminale:

1. `$ roslaunch state_machine sm_startup.launch`

2. `$ roslaunch mastermind 0_main.launch`

3. `$ roslaunch mastermind 4_rtabmap.launch`

Funzionamento standard: SLAM. Argomenti opzionali da includere: 

- "save_map:=true" la mappa costruita viene salvata in locale. 

- "localization:=true" usa la mappa salvata per localizzarsi e non ne costruisce una nuova.

_NB: mettere uno spazio dopo ".launch" e scrivere uno o più dei precedenti argomenti, separati da uno spazio._

4. `$ roslaunch mastermind 7_obstacle_detection.launch`

5. `$ roslaunch navigator manual_nav.launch`

***

## 4.3. Remote PC Code (Lenovo Legion)

Sul Lenovo Legion, eseguire le seguenti operazioni:

### 4.3.1. Connettersi alla rete: (TBD)

Settare l'indirizzo IP (Manual):

> IP: 192.168.0.120

> Subnet Mask: 255.255.192.0

> Gateway: 192.168.0.1

### 4.3.2. Pingare robot

`$ ping 192.168.0.100`

### 4.3.3. bashrc

Aprire il file .bashrc nel percorso "./home/" (aprire esplora risorse ed è lì. Se non lo si vede premere ctrl + H). Assicurarsi che in fondo ci siano le due righe:

`export ROS_MASTER_URI=http://192.168.0.100:11311`

`export ROS_IP=192.168.0.120`

### 4.3.4. roslaunch

**Collegare il joystick wired**. Aprire il terminale e dividerlo in 3 finestre. Eseguire nell'ordine:

1. `$ roslaunch labo_pkg joy_setting.launch`

2. `$ roslaunch labo_pkg rviz.launch`

Darà un errore su occupancy grid, ignorare.

3. `$ rostopic echo /state_string`

_NB: l'ultimo mostrerà i cambi di stato del robot ogniqualvolta lo si modifichi con il joystick._

### 4.3.5. rviz

Se ci sono problemi con l'interfaccia in rviz chiamare.

### 4.3.6. Mappare

Utilizzare il joystick per muovere il robot all'interno dell'ambiente e fare la mappa.

_NB: **L1** abilita, **levette** per muoversi. **Triangle/Y** per provare le lampade_

### 4.3.7. Testare movimento auto

1. Mettere il robot in stato **Auto**

_NB: **L1** abilita il robot, **R1** switcha tra manuale (**Joystick**) e automatico (**Auto**)_

2. In rviz selezionare "2D nav goal". Left click sulla mappa per selezionare il punto dove si vuole andare. Tenere premuto left click e muovere il mouse per regolare l'orientazione. Rilasciare per selezionare orientazione.

