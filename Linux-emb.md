Her kommer alle ting fra Linux/emb.

### 1. dag

Vi aktiverede WSL på vores Windows-computer, og efter det installerede vi Linux Ubuntu fra Microsoft Store. 
Efterfølgende tilføjede vi følgende udvidelser til VS Code: WSL og Python. Vi testede derefter, om vi kunne oprette en fil i vores Linux-system via Visual Studio Code. 
Resten af dagen begyndte vi at udføre øvelser fra denne hjemmeside: [Wargames](https://overthewire.org/wargames/), som lærte os lidt om de kommandoer, vi kan bruge i kommandolinjen.

### 2. dag

Vi oprettede et Linux Raspberry Pi-image på et SD-kort og installerede det på Raspberry Pi. Samtidig satte vi også en computer op med et Linux OS. Efterfølgende installerede vi Sense HAT-modulet på Pi'en og skrev vores første 'Hello World'-script til Sense HAT

### Resten af ugen

Vi fik en Python-kode til et binært ur, og vores opgave var at implementere det, så det ville virke med vores Raspberry Pi, og derefter gennemføre disse opgaver.

* User interface
  * Man skal kunne vælge mellem lodret/vandret visning OG 12/24 timer,
     * både ved programstart, ved at håndtere såkaldte kommandoline argumenter,
     * og med at bruge mini-joysticket på SenseHat'en.

* Lav  dokumentation af programkoden med Docstrings, så dokumentation kan genereres med Doxygen (eller lignende)
  * Lav desuden en man-side, som fungerer som en være en detaljeret brugervejledning.
     * Beskriv kommandolinie parametrene til display-instillingerne,
     * og en vejledning i hvordan man starter og stopper programmet som servic, og hvordan det "enables" som service.

* Programmet skal startes automatisk som en service, som systemd unit.
  * Det skal naturligvis også kunne startes fra kommando linien, med argumenter

* Start og slut teksterne skal natruligvis også vises når service starter og stopper. 
Dette gøre du ved at håntere SIGTERM.
  * Ekstra spørgsmål: Hvordan kan afprøve om sluttesksen bliver udskevet, når maskinen slukkes?

* Lav en Make -file som har
  * clean
  * build
  * install
  * start 
  * start-service
  * stop-service
  * install-service
