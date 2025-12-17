# **Esercizio Yaml Tpsit**

## *Creazione file YAML*
- il nome dell'alunno/a, 
- il voto pratico, 
- quello teorico, 
- se insufficiente calcolando la media e scrivendo sì/no
- un commento sulla prova sostenuta.

```yaml
rubrica:
- Alunno:
    nome: "Alessandro Sanchi"
    voto_pratico: 7.0
    voto_teorico: 6.0
    media: 6.5
    insufficiente: "no"
    commento: "Verifica copiata con chat,2,."
- Alunno:
    nome: "Arlotti Marco"
    voto_pratico: 9.0
    voto_teorico: 2.0
    media: 5.50
    insufficiente: "si"
    commento: "Bravo"
- Alunno:
    nome: "Bruscolini Alberto"
    voto_pratico: 5.0
    voto_teorico: 9.0
    media: 7.0
    insufficiente: "no"
    commento: "ha copiato, ma non lo scoperto"
```

# **Spiegazione del file YAML**

### Il file YAML rappresenta una rubrica di alunni con i seguenti campi
- nome: il nome dell'alunno/a
- voto_pratico: il voto pratico ottenuto
- voto_teorico: il voto teorico ottenuto
- media: la media tra i due voti
- insufficiente: indica se l'alunno è insufficiente (sì/no)
- commento: un commento sulla prova sostenuta

Ogni alunno è rappresentato come un elemento della lista "rubrica", con i relativi dettagli organizzati in una struttura chiave-valore.

## **Creazione file XML**

Abbiamo creato il file xml prendendo spunto dal file yaml.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Rubrica xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="rubrica.xsd">
  <Alunno>
    <nome>Alessandro Sanchi</nome>
    <voto_pratico>7.0</voto_pratico>
    <voto_teorico>6.0</voto_teorico>
    <media>6.5</media>
    <insufficiente>no</insufficiente>
    <commento>Verifica copiata con chat,2,.</commento>
  </Alunno>
  <Alunno>
    <nome>Arlotti Marco</nome>
    <voto_pratico>90</voto_pratico>
    <voto_teorico>2.0</voto_teorico>
    <media>5.5</media>
    <insufficiente>si</insufficiente>
    <commento>Bravo</commento>
  </Alunno>
  <Alunno>
    <nome>Bruscolini Alberto</nome>
    <voto_pratico>5.0</voto_pratico>
    <voto_teorico>9.0</voto_teorico>
    <media>7.0</media>
    <insufficiente>no</insufficiente>
    <commento>ha copiato, ma non lo scoperto</commento>
  </Alunno>
</Rubrica>
```

## **Creazione file XSD**

Abbiamo creato lo schema xsd per validare il file xml.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="Rubrica">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="Alunno" maxOccurs="unbounded">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="nome" type="xs:string"/>
                            <xs:element name="voto_pratico" type="xs:float"/>
                            <xs:element name="voto_teorico" type="xs:float"/>
                            <xs:element name="media" type="xs:float"/>
                            <xs:element name="insufficiente" type="xs:string" minOccurs="0"/>
                            <xs:element name="commento" type="xs:string" minOccurs="0"/>
                        </xs:sequence>
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

---

#  **Riepilogo del Progetto**

### Descrizione Generale

Questo progetto rappresenta lo **sviluppo di un sistema di gestione rubrica scolastica** utilizzando i linguaggi XML e YAML. L'obiettivo principale è creare una struttura dati yaml e poi un file xml e schema xsd derivati da esso per gestire i voti e i commenti degli alunni.

### Attività Realizzate

#### 1. **Creazione dello Schema XSD**

Il file rubrica.xsd [^1] definisce la struttura e i vincoli del documento rubrica.xml.

Contiene:

- **Elemento radice**: Rubrica che contiene una sequenza di elementi Alunno
- **Campi obbligatori**: nome, voto_pratico, voto_teorico, media
- **Campi opzionali**: insufficiente, commento

La validazione consente di garantire **l'integrità dei dati** [^2] . 

#### 2. **Generazione dei File Dati**

- *File YAML* (ibragimov.yaml): Contiene i dati in formato leggibile
- *File XML* (rubrica.xml): Trasformazione dei dati YAML in formato XML 
strutturato
- *File XSD* (rubrica.xsd): Valida lo schema del file XML


---

##  **Checklist di Verifica**

Rispondi alle seguenti domande:

1. **Lo YAML è sintatticamente valido?**
    - [ ] Sì
    - [ ] No

2. **I tipi dei valori XML sono corretti?**
    - [ ] Sì
    - [ ] No

3. **Non ci sono chiavi duplicate o riferimenti mancanti?**
    - [ ] Sì
    - [ ] No

[^1]: XML Schema Definition (XSD) è un linguaggio per definire la struttura e i vincoli dei documenti XML.
[^2]: L'integrità dei dati si riferisce alla correttezza e coerenza dei dati memorizzati in un database o in un file.


