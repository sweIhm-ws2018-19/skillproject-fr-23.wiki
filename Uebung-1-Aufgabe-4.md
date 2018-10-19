Hier ist der komplette Code zur Aufgabe 4 vom Übungsblatt 1.

**Klasse Konto:**

`
import java.util.ArrayList;

public class Konto {
	
	private String bezeichnung;
	private ArrayList <Kunde> zeichnungsberechtiger = new ArrayList<>(); //1..*
	
	public Konto(String bezeichnung, Kunde zeichnungsBerechtiger) {
		this.bezeichnung = bezeichnung;
		this.zeichnungsberechtiger.add(zeichnungsBerechtiger);
	}
	
	public GeldBetrag saldo() {
	}
	
	public void einzahlen(GeldBetrag betrag) {	
	}
}

`

**Klasse Kunde:**

`import java.util.ArrayList;

public abstract class Kunde {
	
	private ArrayList <Konto> konto = new ArrayList<>(); //1..*
	
	public Kunde(String kontoBezeichnung) {
		konto.add(new Konto(kontoBezeichnung, this));
		
		
	}

}`

**Klasse Privatkunde:**

`public class Privatkunde extends Kunde {
	private String vorname;
	private String nachname;
	private Adresse postAdresse;
	
	public Privatkunde(String vorname, String nachname, String kontoBezeichnung, String strasse, int hausnummer, String plz, String ort) {
		super(kontoBezeichnung);
		this.vorname = vorname;
		this.nachname = nachname;
		postAdresse = new Adresse(strasse, hausnummer, plz, ort);
	}

}`

**Klasse Geschaeftskunde:**

`public class Geschaeftskunde extends Kunde {
	
	private String firmenname;
	private Adresse domizilAdresse;
	
	public Geschaeftskunde(String firmenname, String kontoBezeichnung, String strasse, int hausnummer, String plz, String ort) {
		super(kontoBezeichnung);
		this.firmenname=firmenname;
		domizilAdresse = new Adresse(strasse, hausnummer, plz, ort);
	}

}`

**Klasse Adresse:**

`public class Adresse {
	
	private String strasse;
	private int hausnummer;
	private String plz;
	private String ort;
	
	public Adresse (String strasse, int hausnummer, String plz, String ort) {
		this.strasse = strasse;
		this.hausnummer = hausnummer;
		this.plz = plz;
		this.ort = ort;
	}
}`