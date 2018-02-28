# Informe

## Introducció i justificació del programa

* El programa s'ha desenvolupat seguint l'enunciat i procurant complir les especificacions sobre programació estructurada i programació orientada a objectes. 
* S'han aconseguit implementar **tots els punts** però hi ha una variació respecte al resultat d'un dels mètodes. Concretament la variació correspon a l'ordenació: **Els llibres sense categoria apareixen al principi i no pas al final** tal i com demanava l'enunciat.
* El programa és mínimament exigent en el control de dades de entrada i no contempla conversió de tipus ni filtres de cap mena.
### 1. Plantejament del problema
En un primer moment es pensen dues parts lògiques: el menú i els mòduls de processament. 
En un segon estadi s'estudia la lògica del **patró de disseny**. En aquest sentit es decideix estructurar el programa amb una estructura **semi-orientada-a-objectes**, és a dir, una "estructura orientada a objectes" per poder realitzar moltes de les operacions requerides però no totes.

### 2. Solució proposada.
Es proposa una implementació en dos mòduls (menú i control) amb una classe de configuració. 

### 3. Quines classes de java usarem i per què.
* Pel menú i pel control del programa es fan servir dues interfícies amb les seves implementacions: GestorPrincipal, GestorMenu
* Implementació del tipus "llibre"
* Per realitzar el tractament de dades es fa servir la implementació de la classe "Obrador" on hi han tots els mètodes que generen resultats.
* La configuració i els missatges de text estan a la classe "Config"

## Esquema modular 

**->llibre<-**  | **->Config<-**

**->GestorPrincipal** ----->   **GestorMenu** ------> **Obrador**

## Especificació dels mòduls 
Els mòduls són 3: Programa principal, menu, controlador.

## Info extra
* El tractament de dades passa per la classe Obrador.
* Les cerques d'informació i la gestió de dades passen (en la majoria dels casos) per la creació d'una llista de llibres i el següent tractament del llistat. En el cas de la creació de nous llibres, es realitza creant el directori i l'arxiu sense passar per la creació de l'objecte, d'aquí que el sistema no es pot considerar del tot orientat a objectes.



