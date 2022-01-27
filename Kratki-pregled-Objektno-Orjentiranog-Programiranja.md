## Sučelje (Interface)
Sučelje opisuje funkcionalnosti koje neka klasa mora imati da bi mogla biti označena da implementira to sučelje. Klasa može implementirati neograničeni broj sučelja a može nasljeđivati samo jednu klasu, to je prednost sučelja pred abstraktnim klasama. 

Sučelja obično nemaju implementaciju metode koju opsuju, ali u novjim verzijama Jave je i to [dodano](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html) 

Obično se sučelja koriste da različite klase koristiš na isti način. Primjer:

```java
package hr.vgsoft.cookbook;

import java.util.ArrayList;

interface Trkac {
    void trci();
}

interface Suljaci {
    void suljajSe();
}

interface Zavijaci {
    void zavijaj();
}

class Macka implements Trkac, Suljaci {

    @Override
    public void trci() {
        System.out.println("Mačka trči");
    }

    public void mjau() {
        System.out.println("mjau");
    }

    @Override
    public void suljajSe() {
        System.out.println("šuljanje");
    }
}

class Pas implements Trkac, Zavijaci {
    @Override
    public void trci() {
        System.out.println("Pas trči");
    }

    public void vau() {
        System.out.println("vau");
    }

    @Override
    public void zavijaj() {
        System.out.println("VUUUUUU");
    }
}

class Vuk implements Zavijaci {

    @Override
    public void zavijaj() {
        System.out.println("WWWWWWU");
    }
}

class Lav implements Suljaci {

    @Override
    public void suljajSe() {
        System.out.println(".........");
    }
}

public class InterfaceExample {

    public static void main(String[] args) {

        final Macka macka = new Macka();
        final Pas pas = new Pas();
        final Vuk vuk = new Vuk();
        final Lav lav = new Lav();

        final ArrayList<Trkac> trkaci = new ArrayList<>();
        trkaci.add(macka);
        trkaci.add(pas);

        trkaci.forEach(Trkac::trci);

        final ArrayList<Suljaci> suljaci = new ArrayList<>();
        suljaci.add(macka);
        suljaci.add(lav);

        final ArrayList<Zavijaci> zavijaci = new ArrayList<>();
        zavijaci.add(vuk);
        zavijaci.add(pas);

    }
}
``` 

## Apstraktne klase
To su klase koje se ne mogu instancirati s komandom new jer sadrži metode koje nisu implementirane. Takve klase se moraju naslijediti sa konkretnom klasom koja implementira metode koje fale. Te klase se koriste da se implementira neka logika koja je zajednička skupini klasa koje onda nasljeđuju tu apstraktnu klasu i implementiraju samo metode koje su različite za tu specifičnu klasu. Na taj način se zajednička logika nalazi na jednom mjestu i ako treba biti promjenjena mijenja se samo na jednom mjestu.

Primjer:

```java
package hr.vgsoft.cookbook;

abstract class BaseClass {
    public void algorithm() {
        stepOne();
        stepTwo();
    }

    protected abstract void stepTwo();

    protected abstract void stepOne();
}

class KlasaA extends BaseClass {

    @Override
    protected void stepTwo() {
        System.out.println("Korak lijevo");
    }

    @Override
    protected void stepOne() {
        System.out.println("Korak naprijed");
    }
}

class KlasaB extends BaseClass {

    @Override
    protected void stepTwo() {
        System.out.println("Korak desno");
    }

    @Override
    protected void stepOne() {
        System.out.println("Korak natrag");
    }
}

public class AbstractClassExample {

    public static void main(String[] args) {
        final BaseClass klasaA = new KlasaA();
        final BaseClass klasaB = new KlasaB();

        klasaA.algorithm();
        klasaB.algorithm();
    }
}
```

## Final klasa
Ako se pri definiciji klase stavi ključna riječ `final` to znači da se klasa ne može nasljiediti. Klasa se rijetko kad označava s final jer jedino što omogućava je sigurnos u smislu da se ne može promijeniti kod koji je trenutno u klasi.

## [Modifikatori pristupa](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)

Metode u klasi mogu biti označene kao:
* public
* protected
* default (nema nikakvu oznaku), još se naziva i package protected
* private

### Public 
Public metode mogu vidjeti i koristiti sve klase.

### Protected
Protected metode mogu vidjeti sve klase koje nasljeđuju klasu sa tom metodom i sve klase koje su u istom paketu. Metoda se označava s protected ako se želi ostaviti mogućnost da se implementacija naknadno promijeni u podklasama.

### default
Ove metode su vidljive su vidljive svim klasama koje se nalaze u istom paketu ali neće biti vidljive klasama koje nasljeđuju tu klasu ali se nalaze u drugom paketu. 
Ova vrsta se dosta rijetko koristi i obično samo za pisanje ljepših testova, jer se testovi obično nalaze u istom paketu.

### Private
Ove metode su vidljive samo u klasi u kojoj se nalaze. Koriste se za organizaciju koda. Obično će publik metoda u sebi imati pozive prema više private metoda u istoj klasi koje rješavaju dijelove problema.