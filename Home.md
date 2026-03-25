# StructureBloomFilters: Official Documentation

Welcome to the official documentation for **StructureBloomFilters**. This library provides highly optimized, probabilistic data structures for the .NET platform, meticulously designed for maximum memory efficiency and CPU throughput.

## The Theory: What is a Bloom Filter?
A Bloom filter is a space-efficient probabilistic data structure conceived by Burton Howard Bloom in 1970. It is used to test whether an element is a member of a set. 

Unlike standard hash tables or hash sets (`HashSet<T>`) that store the actual elements, a Bloom filter only stores the *mathematical fingerprints* of the data. This results in massive memory savings, but introduces a specific trade-off:
* **False Positives are possible:** The filter might occasionally say an element "is probably in the set" even when it is not. The probability of this happening ($p$) is completely configurable.
* **False Negatives are strictly impossible:** If the filter says an element "is not in the set", you can be 100% certain it is not there.

### How it Works Under the Hood
At its core, an empty Bloom filter is a bit array of $m$ bits, all set to 0. There must also be $k$ different hash functions defined, each of which maps or hashes some set element to one of the $m$ array positions.
1. **Adding an element:** When you add an item, it is fed to the $k$ hash functions, yielding $k$ array positions. The bits at all these positions are set to 1.
2. **Querying an element:** To test for membership, the item is fed to the same $k$ hash functions. If *any* of the bits at the resulting positions is 0, the element is definitely not in the set. If *all* are 1, then either the element is in the set, or the bits have by chance been set to 1 during the insertion of other elements (a false positive).

## Library Architecture
This library consists of three main, production-ready implementations:

1. **Standard Bloom Filter (`BloomFilter<T>`)**
   The highly optimized core utilizing a native `BitArray`. To maximize CPU performance, it avoids running $k$ separate hash algorithms. Instead, it uses the **Double Hashing** technique, computing all $k$ positions via a linear combination of just two robust non-cryptographic hash functions (*MurmurHash3* and *XXHash*).

2. **Counting Bloom Filter (`CountingBloomFilter<T>`)**
   Standard Bloom filters cannot remove items. The Counting variant solves this by replacing single bits with 8-bit counters (`byte[]`). This allows **element deletion** while leveraging native CPU memory alignment for maximum throughput.

3. **Scalable Bloom Filter (`ScalableBloomFilter<T>`)**
   Standard filters degrade in accuracy if you exceed their predefined capacity. The Scalable structure implements the *Composite* design pattern. It dynamically grows by allocating new filter layers with tightening false-positive probabilities whenever the current capacity is reached, ensuring a guaranteed mathematical error rate regardless of data volume.

## Documentation Index

Explore the rest of the wiki to learn how to integrate and use the library:

* 📖 **[Getting Started (Installation & Basic Usage)](Getting-Started)**
* ⚙️ **[Advanced Configuration & The Builder Pattern](Builder-Pattern)**
* 💾 **[Serialization & IO Operations](Serialization)**
* 📊 **[Benchmarks & Performance Metrics](Benchmarks)**