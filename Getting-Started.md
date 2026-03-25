# Getting Started (Installation & Usage)

Welcome! This guide will walk you through the process of installing the `StructureBloomFilters` library and using it in your .NET applications. We will cover the basic setup, creating filters using the Builder pattern, and utilizing advanced structures like the Counting and Scalable filters.

## 1. Installation

The library is distributed as a standard NuGet package. You can install it using your preferred method:

**Option A: .NET CLI (Recommended)**
Open your terminal and run the following command in your project directory:
```bash
dotnet add package StructureBloomFilters
```

**Option B: Package Manager Console (Visual Studio)**
```powershell
Install-Package StructureBloomFilters
```

## 2. Quick Start: The Standard Bloom Filter

Once installed, you need to import the core namespace. We will use the `BloomFilterBuilder` to create a filter. You do not need to calculate the optimal bit array size or the number of hash functions – the Builder handles the complex math for you.

```csharp
using System;
using BloomFilter.BloomFilter;

class Program
{
    static void Main()
    {
        // 1. Create a filter for 10,000 strings with a 1% false-positive rate
        IBloomFilter<string> filter = BloomFilterBuilder<string>.Create()
            .WithCapacity(10000)
            .WithFalsePositiveRate(0.01)
            .Build();

        // 2. Add elements to the filter
        filter.Add("Alice");
        filter.Add("Bob");

        // 3. Query the filter
        Console.WriteLine(filter.Contains("Alice"));   // Output: True
        Console.WriteLine(filter.Contains("Charlie")); // Output: False (most likely)
    }
}
```

## 3. The Counting Bloom Filter (Supporting Deletions)

Standard Bloom filters do not support removing elements. If your use case requires element deletion, build a `CountingBloomFilter` instead:

```csharp
using BloomFilter.BloomFilter;

// Note the use of .BuildCounting() instead of .Build()
ICountingBloomFilter<int> countingFilter = BloomFilterBuilder<int>.Create()
    .WithCapacity(5000)
    .WithFalsePositiveRate(0.05)
    .BuildCounting();

countingFilter.Add(42);
Console.WriteLine(countingFilter.Contains(42)); // Output: True

// Remove the element safely
countingFilter.Remove(42);
Console.WriteLine(countingFilter.Contains(42)); // Output: False
```

## 4. The Scalable Bloom Filter (Dynamic Growth)

If you do not know the exact number of elements in advance, a standard filter's accuracy will degrade as it overfills. The `ScalableBloomFilter` automatically grows by allocating new internal layers when needed.

*Note: Currently, the Scalable filter is initialized directly, wrapping the Builder logic internally.*

```csharp
using BloomFilter.BloomFilter;

// Initialize a scalable filter
// (Assuming standard constructor parameters based on your architecture)
var scalableFilter = new ScalableBloomFilter<string>(
    initialCapacity: 1000, 
    targetFalsePositiveRate: 0.01
);

// You can keep adding elements indefinitely. 
// The filter will automatically scale when it reaches 1,000 items.
for (int i = 0; i < 5000; i++)
{
    scalableFilter.Add($"Item_{i}");
}
```

## 5. Saving and Loading (Serialization)

You can easily save the state of your filter to a file or stream and load it later, which is perfect for distributed systems or persistent caching.

```csharp
using BloomFilter.BloomFilter;
using BloomFilter.IO;

// Assuming 'filter' is already created and populated
var serializer = new BloomFilterSerializer();

// Save to disk
serializer.Save(filter, "my_filter_state.bin");

// Load from disk
IBloomFilter<string> loadedFilter = serializer.Load("my_filter_state.bin");
```