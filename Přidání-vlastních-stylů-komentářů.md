Pokud budete přidávat úplně nový jazyk a budete chtít počítat komentáře, pravděpodobně budete muset definovat nový styl komentářů. Styly komentářů můžete definovat v dokumentu s názvem <code><u>comment styles.xml</u></code>, který musí být stejně jako dokument s definovanými typy souborů umístěn v adresáři, ve kterém je program spouštěn.

Struktura dokumentu je popsána v [tomto souboru](https://github.com/Hartrik/Line-Counter-II/blob/master/src/cz/hartrik/linecount/analyze/supported/comment%20styles.xsd). Pokud nebude vyhovovat, dojde k výjimce a k zobrazení dialogu s chybovou zprávou.

Výchozí styly komentářů naleznete [zde](https://github.com/Hartrik/Line-Counter-II/blob/master/src/cz/hartrik/linecount/analyze/supported/comment%20styles.xml).

#### Příklad
Takto by mohl vypadat obsah souboru <code><u>comment styles.xml</u></code> s vlastními styly komentářů pro jazyk PHP.

*(Jazyk PHP je mezi výchozími styly)*

``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<comment-styles>

    <comment-style name="PHP">
        <!-- tři druhy komentářů, které v PHP existují -->
        <comment start="#" />
        <comment start="//" />
        <comment start="/\*" end="\*/" />

        <!-- komentáře jsou ignorovány uvnitř řetězcových literálů
             (PS: je také nutné myslet na escape sekvence!) -->
        <ignore start="&quot;" end="([^\\]&quot;|^&quot;)" />
        <ignore start="&apos;" end="([^\\]&apos;|^&apos;)" />
    </comment-style>

</comment-styles>
```

##### Použití
Obsah souboru <code><u>file types.xml</u>
``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<file-types>
    <file-type name="PHP: Hypertext Preprocessor" type="SOURCE" comment-style="PHP">
        <filter regex=".*\.php$" />
    </file-type>
</file-types>
```