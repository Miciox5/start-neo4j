# Neo4j con Neosemantics (n10s)

Setup Neo4j in Docker con il plugin **Neosemantics (n10s)** per importare e lavorare con RDF/OWL.

---

## 1. Avviare Neo4j e accedere alla UI

Avvia i servizi:

```bash
docker compose up -d
```

**Interfaccia web (Browser):**  
Apri nel browser:

- **http://localhost:7474**

Accedi con:
- **Username:** `neo4j`
- **Password:** `password`

**Bolt (driver/app):**  
`bolt://localhost:7687`

Per fermare:

```bash
docker compose down
```

---

## 2. Plugin Neosemantics (n10s)

### Configurazione già presente

- In **`conf/neo4j.conf`** è già impostato:
  ```properties
  dbms.unmanaged_extension_classes=n10s.endpoint=/rdf
  ```
- Nel **docker-compose** è usato `NEO4JLABS_PLUGINS='["apoc", "n10s"]'`: Neo4j scarica e attiva automaticamente **APOC** e **n10s** al primo avvio (non serve mettere manualmente i `.jar` in `./plugins` se usi questa modalità).

### Se usi i JAR manuali in `./plugins`

Se preferisci non usare `NEO4JLABS_PLUGINS` e installare a mano:

1. Scarica il `.jar` compatibile con la tua versione di Neo4j da:  
   [Neosemantics – Releases](https://github.com/neo4j-labs/neosemantics/releases)
2. Copia il file in `./plugins/`
3. Tieni la riga in `conf/neo4j.conf` come sopra e riavvia il container

### Verifica installazione

In Neo4j Browser (Cypher), elenca le procedure n10s:

```cypher
SHOW PROCEDURES YIELD name, description
WHERE name STARTS WITH 'n10s'
RETURN name, description;
```

Verifica l’endpoint HTTP:

```http
GET http://localhost:7474/rdf/ping
```

(es. da browser o da uno strumento come curl/Postman.)

---

## 3. Importare un’ontologia da URI con n10s

### Inizializzare il grafo per RDF

Prima di importare RDF/ontologie, inizializza la configurazione e (se richiesto) il vincolo su `Resource`:

```cypher
CALL n10s.graphconfig.init();
```

Se il grafo è vuoto e ti viene chiesto il constraint:

```cypher
CREATE CONSTRAINT n10s_unique_uri IF NOT EXISTS
FOR (r:Resource) REQUIRE r.uri IS UNIQUE;
```

Poi ripeti `CALL n10s.graphconfig.init();` se necessario.

### Importare l’ontologia da URL

Usa la procedura **`n10s.onto.import.fetch`**: passa l’URI dell’ontologia e il formato di serializzazione (`"Turtle"`, `"RDF/XML"`, `"N-Triples"`, ecc.).

Esempio (ontologia di esempio in Turtle):

```cypher
CALL n10s.onto.import.fetch(
  "https://github.com/neo4j-labs/neosemantics/raw/3.5/docs/rdf/vw.owl",
  "Turtle"
);
```

Esempio con un’ontologia in RDF/XML:

```cypher
CALL n10s.onto.import.fetch("https://example.com/ontology.owl", "RDF/XML");
```

### Cosa viene importato

- Classi (`rdfs:Class`, `owl:Class`) → nodi con label `Class` (proprietà `uri`, `name`)
- Gerarchie di classi (`rdf:subClassOf`) → relazioni `SCO`
- Proprietà (Object/Datatype, `rdfs:Property`) → nodi `Relationship` / `Property`
- Gerarchie di proprietà (`rdfs:subPropertyOf`) → relazioni `SPO`
- Dominio e range (`rdfs:domain`, `rdfs:range`) → relazioni `DOMAIN`, `RANGE`

### Verificare che l’import sia andato a buon fine

Dopo l’import, in Neo4j Browser esegui una di queste query per controllare che i nodi ci siano:

**Tutti i nodi (anteprima del grafo):**

```cypher
MATCH (n) RETURN n LIMIT 100;
```

**Solo le classi dell’ontologia:**

```cypher
MATCH (c:Class) RETURN c.uri, c.name LIMIT 50;
```

**Gerarchia delle classi (sotto-classe di):**

```cypher
MATCH p = (:Class)-[:SCO*]->(:Class) RETURN p LIMIT 100;
```

Se queste query restituiscono risultati, l’import dell’ontologia è avvenuto correttamente.

### Import da testo (inline)

Se hai l’ontologia come stringa (es. Turtle o N-Triples):

```cypher
CALL n10s.onto.import.inline(
  "<http://example.org/MyClass> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <http://example.org/Thing> .",
  "N-Triples"
);
```

### Parametri opzionali del grafo

Puoi personalizzare label e tipi di relazione tramite `n10s.graphconfig.init()` prima dell’import, ad esempio:

```cypher
CALL n10s.graphconfig.init({
  classLabel: 'Category',
  objectPropertyLabel: 'Rel',
  dataTypePropertyLabel: 'Prop',
  subClassOfRel: 'SCO',
  subPropertyOfRel: 'SPO',
  domainRel: 'DOMAIN',
  rangeRel: 'RANGE'
});

CALL n10s.onto.import.fetch("https://example.com/ontology.owl", "Turtle");
```

---

## Riferimenti

- [Neosemantics – Installation](https://neo4j.com/labs/neosemantics/installation/)
- [Neosemantics – Importing ontologies](https://neo4j.com/labs/neosemantics/4.2/importing-ontologies/)
- [Neosemantics – GitHub](https://github.com/neo4j-labs/neosemantics)
