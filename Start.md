# Rychlý start (Instalace a použití)

Vítejte! Tento průvodce vás provede procesem instalace knihovny `StructureBloomFilters` a jejím použitím ve vašich .NET aplikacích. Projdeme si základní nastavení, vytváření filtrů pomocí návrhového vzoru Builder a využití pokročilých struktur, jako jsou počítací (Counting) a škálovatelné (Scalable) filtry.

## 1. Instalace

Knihovna je distribuována jako standardní NuGet balíček. Můžete ji nainstalovat vámi preferovaným způsobem:

**Možnost A: .NET CLI (Doporučeno)**
Otevřete terminál a ve složce vašeho projektu spusťte následující příkaz:
```bash
dotnet add package StructureBloomFilters
```

**Možnost B: Package Manager Console (Visual Studio)**
```powershell
Install-Package StructureBloomFilters
```

## 2. Rychlý start: Standardní Bloomův filtr

Po instalaci je nutné importovat hlavní jmenný prostor (namespace). K vytvoření filtru použijeme `BloomFilterBuilder`. Nemusíte složitě počítat optimální velikost bitového pole nebo počet hashovacích funkcí – Builder tuto složitou matematiku vyřeší za vás.

```csharp
using System;
using BloomFilter.BloomFilter;

class Program
{
    static void Main()
    {
        // 1. Vytvoření filtru pro 10 000 řetězců s povolenou chybovostí 1 %
        IBloomFilter<string> filter = BloomFilterBuilder<string>.Create()
            .WithCapacity(10000)
            .WithFalsePositiveRate(0.01)
            .Build();

        // 2. Přidání prvků do filtru
        filter.Add("Alice");
        filter.Add("Bob");

        // 3. Dotazování filtru (ověření přítomnosti)
        Console.WriteLine(filter.Contains("Alice"));   // Výstup: True
        Console.WriteLine(filter.Contains("Charlie")); // Výstup: False (s největší pravděpodobností)
    }
}
```

## 3. Počítací filtr (Podpora mazání prvků)

Standardní Bloomovy filtry nepodporují odebírání prvků. Pokud váš případ užití vyžaduje mazání dat, vytvořte místo toho `CountingBloomFilter`:

```csharp
using BloomFilter.BloomFilter;

// Všimněte si použití .BuildCounting() místo .Build()
ICountingBloomFilter<int> countingFilter = BloomFilterBuilder<int>.Create()
    .WithCapacity(5000)
    .WithFalsePositiveRate(0.05)
    .BuildCounting();

countingFilter.Add(42);
Console.WriteLine(countingFilter.Contains(42)); // Výstup: True

// Bezpečné odebrání prvku
countingFilter.Remove(42);
Console.WriteLine(countingFilter.Contains(42)); // Výstup: False
```

## 4. Škálovatelný filtr (Dynamický růst)

Pokud předem neznáte přesný počet prvků, přesnost standardního filtru se při přeplnění dramaticky sníží. `ScalableBloomFilter` automaticky roste tím, že v případě potřeby alokuje nové interní vrstvy.

*Poznámka: V současné době se škálovatelný filtr inicializuje přímo a logiku Builderu zapouzdřuje interně.*

```csharp
using BloomFilter.BloomFilter;

// Inicializace škálovatelného filtru
var scalableFilter = new ScalableBloomFilter<string>(
    initialCapacity: 1000, 
    falsePositiveRate: 0.01
);

// Prvky můžete přidávat donekonečna. 
// Filtr se automaticky naškáluje, jakmile dosáhne kapacity 1 000 prvků.
for (int i = 0; i < 5000; i++)
{
    scalableFilter.Add($"Item_{i}");
}
```

## 5. Ukládání, načítání a export stavu

Knihovna poskytuje modul `IO` pro řešení persistence vašich filtrů.

### 5.1 Binární serializace (Pro ukládání/přenos)
Použijte `BloomFilterSerializer` pro bezpečné uložení přesného paměťového stavu libovolného filtru do binárního souboru.

```csharp
using System.IO;
using BloomFilter.BloomFilter;
using BloomFilter.IO;

var serializer = new BloomFilterSerializer();

// Uložení na disk
using (var stream = new FileStream("my_filter_state.bin", FileMode.Create))
{
    serializer.Save(filter, stream);
}

// Načtení ze souboru
IBloomFilter<string> loadedFilter = serializer.Load("my_filter_state.bin");
```

### 5.2 JSON Export (Pro ladění a čitelnost)
Pokud potřebujete prozkoumat vnitřní stav filtru (matematicky vygenerované parametry a surové bitové pole či pole čítačů), použijte `BloomFilterExporter`.

```csharp
using System;
using BloomFilter.IO;

// Předpokládáme, že 'filter' je již vytvořen a naplněn daty
var exporter = new BloomFilterExporter();

// Export stavu filtru do formátovaného JSON řetězce
string jsonString = exporter.ExportToJson(filter);
Console.WriteLine(jsonString);
```

**Příklad JSON výstupu (Klasický filtr):**
```json
{
  "Type": "Classic",
  "Parameters": {
    "M": 95851,
    "K": 7,
    "Capacity": 10000,
    "FalsePositiveRate": 0
  },
  "Data": "00000000000000001000000000..."
}
```