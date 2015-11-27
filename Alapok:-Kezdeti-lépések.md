Kezdeti lépések
===============

Ez az oldal elmagyarázza, hogy hogyan láthatsz neki egységtesztek írásának néhány perc alatt.

A kód letöltése
---------------

Minden programkönyvtár használatának első lépése a megfelelő telepítés. A pawn-test legfrissebb
verzióját a repository [ezen](https://github.com/marcellp/pawn-test/releases) oldaláról
töltheted le.

Ha érdekel a legfrissebb, fejlesztés alatt álló forráskód, akkor vagy klónozd a git repository-t,

    git clone https://github.com/marcellp/pawn-test.git

vagy töltsd le a ZIP archívumot:

    curl -OL https://github.com/marcellp/pawn-test/archive/master.zip

A könyvtár használata
---------------------

Ahhoz, hogy a pawn-testet egy PAWN projektben használhasd, másold át az `src` könyvtárat
a projekted `pawn-include` könyvtárába, majd nevezd át a mappát `pawn-test`-re.

Az alap konfigurációval történő futtatáshoz ágyazd be a bootstrapper fejlécfájlt:

    #include <pawn_test/pawn_test>
  
Ha egyedi konfigurációs beállításokat akarsz megadni, szerkesztened kell a forráskönyvtárban
lévő `config.inc` fájlt.

Egy egyszerű teszt
-------------------

Írjunk egy egyszerű függvényt és egy egységtesztet:

    forward CheckAnswer();

    stock AddOne(x)
    {
        return x + 1;
    }

    public CheckAnswer()
    {
        return PawnTest_Assert( AddOne(5) == 7, "AddOne(5) != 7" );
    }

    main()
    {
        new TestSuite = PawnTest_InitSuite("My First Unit Test");

        PawnTest_AddCase(TestSuite, "CheckAnswer");
        PawnTest_Run(TestSuite);

        PawnTest_DestroySuite(TestSuite);
    }

Ezen kód, futtatás után, az alábbi üzenetekkel tér vissza:

    [==========] running test suite "My First Unit Test" w/ 1 test case(s)...
    [ RUN      ] test "CheckAnswer" (100%)
                 assertion "AddOne(5) != 7" failed.
    [     FAIL ] test "CheckAnswer" (1 ms, 0.001 s in total).
    [==========] test suite "My First Unit Test" (#0) finished, 1 test(s) ran.
    [  FAILED  ] 1/1 test(s) failed.
    [==========] testing stopped.

Mint láthatjuk, a tesztfüggvényünk hibát észlelt, mivel a függvény nem az
elvárt értékkel tért vissza.