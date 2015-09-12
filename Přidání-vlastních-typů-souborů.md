Přidání dalších typů souborů není složité, stačí vytvořit soubor s názvem <code><u>file types.xml</u></code> a v něm nové typy souborů definovat. Tento soubor poté musí být umístěn v adresáři, ve kterém je program spouštěn, aby mohl být při zapnutí načten.

Struktura dokumentu je popsána v [tomto souboru](https://github.com/Hartrik/Line-Counter-II/blob/master/src/cz/hartrik/linecount/analyze/supported/file%20types.xsd).

Dokument s výchozími typy souborů naleznete [zde](https://github.com/Hartrik/Line-Counter-II/blob/master/src/cz/hartrik/linecount/analyze/supported/file%20types.xml) a soubor s definovanými styly komentářů [zde](https://github.com/Hartrik/Line-Counter-II/blob/master/src/cz/hartrik/linecount/analyze/supported/comment%20styles.xml).

### Příklad 1
> Chci spočítat také všechny obrázky.

Obsah souboru <code><u>file types.xml</u></code> může být následující:
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<file-types>
    <file-type name="Images" type="UNKNOWN" comment-style="NONE">
        <filter regex="(?i).*\.(png|jpe?g|gif|bmp)$" />
            <!-- (?i) = na velikosti znaků nezáleží -->
    </file-type>
</file-types>
```
Bude zjišťován počet souborů a celková velikost v bajtech.

### Příklad 2
> Používám zvláštní příponu `.mycss` pro své soubory s kaskádovými styly a chci je také spočítat.

Podobné problémy mohou být řešeny dvěma způsoby:

#### Vytvořením nového typu souboru
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<file-types>
    <file-type name="My CSS" type="SOURCE" comment-style="CSS">
        <filter regex=".*\.mycss$" />
    </file-type>
</file-types>
```

#### Přepsáním stávajícího filtru
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<file-types>
    <file-type name="CSS" type="SOURCE" comment-style="CSS">
        <filter regex=".*\.(css|mycss)$" />
    </file-type>
</file-types>
```

Záleží na osobních preferencích.

### Příklad 3
> Chtěl bych rozlišovat jazyky založené na XML.

Ve výchozím nastavení filtr pro jazyk XML filtruje i několik dalších, na něm založených formátů.
Pokud chceme tyto soubory sledovat samostatně, musíme nejprve přepsat stávající filtr.

Obsah souboru <code><u>file types.xml</u></code> bude následující:
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<file-types>

    <!-- Přepsání vestavěného filtru tak, aby filtroval pouze 
         soubory s příponou .xml -->
    <file-type name="XML" type="SOURCE" comment-style="XML">
        <filter regex=".*\.xml$" />
    </file-type>

    <file-type name="FXML" type="SOURCE" comment-style="XML">
        <filter regex=".*\.fxml$" />
    </file-type>
    
    <file-type name="XSD" type="SOURCE" comment-style="XML">
        <filter regex=".*\.xsd$" />
    </file-type>

    <!-- atd...  -->

</file-types>
``` 