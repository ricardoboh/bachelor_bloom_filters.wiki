# StructureBloomFilters: Oficiální dokumentace

Vítejte v oficiální dokumentaci knihovny **StructureBloomFilters**. Tato knihovna poskytuje vysoce optimalizované, pravděpodobnostní datové struktury pro platformu .NET, navržené pro maximální paměťovou efektivitu a propustnost procesoru.

## Teorie: Co je Bloomův filtr?
Bloomův filtr je prostorově efektivní pravděpodobnostní datová struktura, kterou navrhl Burton Howard Bloom v roce 1970. Slouží k testování, zda je prvek členem dané množiny.

Na rozdíl od standardních hashovacích tabulek (`HashSet<T>`), které ukládají samotná data, Bloomův filtr ukládá pouze jejich *matematické otisky*. To přináší obrovskou úsporu paměti, ale vyžaduje specifický kompromis:
* **Falešně pozitivní výsledky jsou možné:** Filtr může tvrdit, že prvek "pravděpodobně obsahuje", i když to není pravda. Pravděpodobnost této chyby ($p$) je plně konfigurovatelná.
* **Falešně negativní výsledky jsou nemožné:** Pokud filtr odpoví, že prvek "neobsahuje", máte 100% jistotu, že tam prvek skutečně není.

### Jak to funguje
Základem prázdného filtru je bitové pole o velikosti $m$ bitů, které jsou inicializovány na hodnotu 0. Dále je definováno $k$ nezávislých hashovacích funkcí, které mapují vstupní data na pozice v tomto poli.
1. **Vkládání prvku:** Vkládaný prvek je zpracován $k$ hashovacími funkcemi, čímž získáme $k$ indexů. Bity na těchto indexech se v poli přepnou na 1.
2. **Dotazování na prvek:** Při ověřování přítomnosti se prvek opět prožene stejnými $k$ funkcemi. Pokud je *alespoň jeden* z výsledných bitů 0, prvek v množině 100% není. Pokud jsou *všechny* bity 1, prvek se v množině buď nachází, nebo byly dané bity přepnuty jinými prvky (falešná pozitivita).

## Architektura knihovny
Knihovna se skládá ze tří hlavních implementací připravených pro produkční nasazení:

1. **Standardní Bloomův filtr (`BloomFilter<T>`)**
   Vysoce optimalizované jádro využívající nativní `BitArray`. Pro maximalizaci výkonu procesoru nepočítá $k$ různých hashů, ale využívá techniku **Double Hashing**. Všechny pozice generuje lineární kombinací dvou rychlých nekryptografických funkcí (*MurmurHash3* a *XXHash*).

2. **Počítací filtr (`CountingBloomFilter<T>`)**
   Klasický filtr neumožňuje mazání dat. Tato varianta problém řeší nahrazením jednotlivých bitů za 8bitové čítače (`byte[]`). To umožňuje **bezpečné mazání prvků** při zachování maximální rychlosti díky přirozenému zarovnání paměti procesoru.

3. **Škálovatelný filtr (`ScalableBloomFilter<T>`)**
   Pokud standardní filtr přeplníte, jeho chybovost prudce stoupne. Škálovatelná struktura využívá návrhový vzor *Composite*. Jakmile je kapacita vyčerpána, filtr automaticky roste (alokuje novou vrstvu se zpřísněnou chybovostí), čímž si udržuje garantovanou přesnost bez ohledu na objem vkládaných dat.

## Obsah dokumentace

Prozkoumejte další stránky Wiki a zjistěte, jak knihovnu používat:

* **[Rychlý start (Instalace a použití)](Getting-Started-CZ)**
* **[Pokročilá konfigurace a návrhový vzor Builder](Builder-Pattern-CZ)**
* **[Serializace a ukládání filtrů](Serialization-CZ)**
* **[Výkonnostní testy a Benchmarky](Benchmarks-CZ)**