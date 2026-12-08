---
title: "How Unique Is a Unique ID? Exploring Identifier Generation in Java"
description: "Which fields keep Java identifiers distinct across threads, processes and restarts? Comparing controlled collisions, UUIDv7 and measured generation costs."
categories: [Java, Identifiers]
tags: [java, uuid, concurrency, snowflake, ulid, jmh]
toc: true
---

Recently, I started thinking about how to implement a simple unique identifier generator in Java without using any existing libraries. My first idea was to read the current timestamp, the process ID (PID) and the thread ID, then append a random number.

At first glance, this looks like a reasonable approach. But what does each of these values actually contribute to uniqueness? Do I need all four of them, and under what circumstances could two calls return the same identifier?

I started with timestamps and counters, then tried random identifiers and a Snowflake-style generator. I also wanted to see what the standard UUID factories provide, especially the UUIDv7 factory added in JDK 26, and how they compare with the third-party libraries I could already use on JDK 21.

## What do we mean by a unique identifier?

Before looking at different implementations, I think it is important to understand what we actually mean by uniqueness. Do we need identifiers to be unique within one thread, across all threads in a JVM, or across different machines? And do they need to remain unique after an application restart?

Consider two JVMs, each generating numbers from 1 to 100. Within each JVM all the values are distinct, but if we try to use the combined results as keys in one table, we end up with only 100 different keys.

| Scope | Which calls must the ID distinguish? |
| --- | --- |
| Thread | Calls by one thread |
| Generator | All calls to one generator, including concurrent callers |
| JVM | Calls across the relevant generators and threads in one JVM |
| Host | Calls from separate processes on one machine |
| Distributed | Calls from independent machines |
| Persistent | Calls on either side of restarts for the lifetime of the data |

The last row adds a time requirement to any of the other scopes. A counter can guarantee distinct values for callers sharing its state until it is reset or completes a full cycle. For random identifiers, collision probability depends on the distribution and independence of the draws. A database uniqueness constraint provides an additional check when the value is inserted.

A Snowflake-style generator can guarantee uniqueness across machines if each active generator owns an exclusive node ID and never reuses a timestamp and sequence for that node. That requires handling clock rollback, sequence exhaustion and restart, and rejecting timestamps outside the range the ID can encode.

## Timestamp-based identifiers

The simplest implementation I tried returned the current Unix time in milliseconds as a `long`.

```java
long id = System.currentTimeMillis();
```

I ran a simple experiment on an Apple M5 using OpenJDK 26. Out of 10,000 sequential calls to `System.currentTimeMillis()`, I got only two distinct values. I then repeated the experiment using `System.nanoTime()` and got 8,258 distinct values. In both cases I added each returned value to a set, so the results also depend on how much time the loop takes to perform that operation. [Recorded clock experiment](https://github.com/dmarkov20/engineering-examples/blob/main/java/unique-id/results/jdk26-demo.txt)

Milliseconds and nanoseconds are the *units* in which the values are represented. Clock *resolution* is the smallest change the source can distinguish, *precision* describes repeatability under comparable conditions, and *accuracy* describes agreement with a reference time. In this experiment, I was interested in how many different values the two methods could actually return, rather than in clock accuracy. Measuring accuracy would require a reference clock.

Another important point is that `System.nanoTime()` has an arbitrary origin and is intended for measuring elapsed time. We can subtract two readings obtained in the same JVM, but we cannot rely on readings from different JVMs to represent comparable creation times.

The next thing I tried was adding the current thread ID, obtained using `Thread.currentThread().threadId()`. With a fixed clock, eight platform threads making 20 calls each produced eight distinct timestamp/thread combinations. I got the same result with eight virtual threads. A Java thread has a stable, positive ID during its lifetime, so this helps distinguish calls from different threads. However, all 20 calls from one thread can still return the same timestamp, and a different JVM has its own set of thread IDs.

## Generating identifiers using atomic counters

```java
private static final AtomicLong SEQUENCE = new AtomicLong();

public static long nextId() {
    return SEQUENCE.incrementAndGet();
}
```

Unlike the timestamp-based implementation, an atomic counter can guarantee distinct values. `incrementAndGet()` increments the value and returns the result as one atomic operation. Assuming the counter is not reset, callers sharing it receive distinct values for a full cycle of 2⁶⁴ increments. Signed numeric ordering breaks earlier, when `Long.MAX_VALUE` is followed by `Long.MIN_VALUE`. Also, a thread delayed after the increment may deliver its ID after another thread that received a subsequent value.

A static field belongs to one loaded copy of the class, so two independent class loaders can each have their own counter. Similarly, a new JVM or another independent counter can start from the same initial value. In both my parallel and sequential restart experiments, two child JVMs generated 200 IDs in total, but only 100 were distinct.

All threads using the same `AtomicLong` also have to update the same value, which can become a point of contention. `LongAdder` distributes increments across multiple cells and calculates their sum. However, it does not provide an equivalent of `AtomicLong.incrementAndGet()` that atomically increments a shared sequence and returns a distinct value to each caller. I will return to performance later in the article.

## Random identifiers and entropy

Another obvious option is to use random numbers. An `int` can represent 32 bits, a `long` 64 bits, and two `long` values can represent 128 bits. Does this mean that calling `nextLong()` twice gives us 128 bits of independent randomness? Consider the following example, where both calls are made sequentially using a generator owned by one thread.

```java
Random random = new Random(42);
long high = random.nextLong();
long low = random.nextLong();
```

Java's `Random` has 48 bits of internal state. Once I choose that state, both outputs are determined. Across all starting states there are at most 2⁴⁸ reachable ordered pairs, even though I can write each pair as 32 hex digits. In the seeded replay test, two generators given 42 reproduce exactly the same pair.

![A 48-bit Random state produces one 64-bit long, then another from the updated state. The concatenation holds 128 bits.](/assets/img/unique-id/random-state-output.svg)

The amount of initial entropy depends on how the starting state is chosen. With the fixed seed above, the entire sequence can be reproduced. A 128-bit representation does not mean that we have 128 bits of independent randomness. To estimate collision probability, we also need to know how the seeds are distributed and how successive outputs depend on one another. Simply replacing 128 with 48 in the birthday formula for independent draws would describe a different experiment.

I also included examples using `ThreadLocalRandom.current()`, a `SplittableRandom` per worker, `L64X128MixRandom` through the `RandomGenerator` API, and a shared `SecureRandom`. The first three provide options for independent worker state or reproducible computations. If the identifier also needs to be unpredictable, I would use a properly seeded `SecureRandom`. Passing statistical tests or observing no duplicates does not establish either cryptographic security or future uniqueness.

## When should I expect a collision?

Suppose I draw `n` identifiers independently and uniformly from `M` possible values. If the first two draws differ, the third must avoid two values, so its chance of keeping all three distinct is `1 − 2/M`. For `n ≤ M`, their product gives `q`, the exact probability of no collision. The index `k` runs from 0 to `n − 1`.

```text
q = ∏ (1 − k/M)
P(at least one collision) = 1 − q
```

With more than `M` draws a collision is certain. For sparse draws in a large space, the birthday approximation avoids evaluating a product with one factor per draw. There are `n(n − 1)/2` pairs, each with a `1/M` chance of matching. Their **expected number of matches** is `pairs = n(n − 1)/(2M)`. The approximate **probability of at least one match** is `1 − exp(−pairs)`. The Java example evaluates it as `-Math.expm1(-pairs)`. For small `x`, `Math.expm1(x)` computes `exp(x) − 1` accurately even when rounding `exp(x)` first would lose those small differences.

| Random bits | Draws | Probability of at least one collision |
| ---: | ---: | ---: |
| 32 | 100,000 | 68.8% |
| 64 | 1 billion | 2.67% |
| 122 | 1 billion | 9.40 × 10⁻¹⁸ % |

![Collision probability from 0 to 100 percent as the number of draws increases on a logarithmic scale, for 16, 32 and 64 random bits.](/assets/img/unique-id/collision-probability.svg)

In the 32-bit example, the expected number of colliding pairs is about 1.164, whereas a probability can only range from zero to one. I also ran a seeded experiment generating 1,000 values in a 16-bit space. I got 993 distinct values, seven repeated observations and seven colliding pairs, compared with an expected 7.62 pairs. The two counts do not always have to be equal: a value occurring three times contributes two repeats and three pairs. Similarly, observing no duplicates in a finite experiment does not mean that collision probability is zero.

## Building and evaluating a composite identifier

Coming back to my original idea, the implementation I had in mind was something like this. In the executable version I cache the PID and keep the formatting of the suffix separate so that I can also test it with explicitly supplied values.

```java
public static String nextId() {
    long time = System.currentTimeMillis();
    long pid = ProcessHandle.current().pid();
    long thread = Thread.currentThread().threadId();
    long random = ThreadLocalRandom.current().nextLong();
    return time + "-" + pid + "-" + thread + "-" + Long.toUnsignedString(random, 16);
}
```

![Timestamp 1700000000000, process 1234, thread 21 and random value 42 encoded as 2a, joined by hyphens.](/assets/img/unique-id/composite-id.svg)

To see what each field contributes, I wrote a small experiment in which I set all fields to known values and then changed one field at a time. The table below shows the number of **distinct** strings returned by each implementation. There are two calls in each scenario, except for the clock rollback scenario, where there are three. [Executable experiment](https://github.com/dmarkov20/engineering-examples/blob/main/java/unique-id/core/src/main/java/examples/uniqueid/CompositeExperiment.java)

| Changed input | Time + random | Add PID | Add thread too | Full prefix + counter |
| --- | ---: | ---: | ---: | ---: |
| None | 1 | 1 | 1 | 1 |
| PID only | 1 | 2 | 2 | 2 |
| Thread only | 1 | 1 | 2 | 2 |
| Random draw only | 2 | 2 | 2 | 1 |
| Timestamp only | 2 | 2 | 2 | 2 |
| Time 1000, 1001, 1000, continuing counter | 2 | 2 | 2 | 3 |
| Restart with reused metadata and seed | 1 | 1 | 1 | 1 |
| Two hosts with overlapping metadata and seed | 1 | 1 | 1 | 1 |

Adding the PID helps when calls come from processes with different PIDs, and adding the thread ID helps when they come from different live threads in the same process. However, Linux PID namespaces allow containers to see the same numeric PID, and the OS can reuse a PID after a process exits. If the timestamp, PID and thread ID all repeat, the suffix determines whether the IDs collide.

With one shared, non-repeating counter, randomness is unnecessary. When I gave each producer its own counter starting at zero, I reproduced the collision.

I then repeated the investigation using two independent child JVMs, each generating 100 identifiers. With real clocks and different child PIDs, both the full random and the full counter implementations produced 200 distinct strings.

To understand what happens when the random values are repeated, I supplied a fixed timestamp and used `new Random(42)` in both JVMs. As expected, the two processes generated the same sequence and I got only 100 distinct strings from 200 draws. Including their actual PIDs increased the number of distinct strings to 200. Adding the actual thread IDs did not change that result.

Finally, I supplied the same simulated PID (1234) and thread ID (21) to both JVMs instead of using their actual identities. The result was again 100 distinct strings, including in the sequential experiment where the first JVM exited before the second started. In this case, both the repeated seed and the overlapping process metadata were introduced deliberately; the experiment does not show that they occur automatically in normal operation. [Child identities and outputs](https://github.com/dmarkov20/engineering-examples/blob/main/java/unique-id/results/jdk26-revision2/experiments.txt)

This gives a way to calculate what the extra fields contribute. Different unambiguously encoded prefixes cannot collide. For each distinct prefix, count the draws `nᵢ`. The expected total number of equal pairs is the sum of `nᵢ(nᵢ − 1)/(2M)` over all prefixes, assuming independent uniform suffixes in a space of size `M`. One million JDK UUIDv7 draws sharing one millisecond give about 2.65 × 10⁻¹¹ probability of any collision. Spreading them evenly over 1,000 milliseconds gives about 2.64 × 10⁻¹⁴. A clock rollback adds draws back to an old bucket.

There are also practical considerations. The composite string exposes the timestamp, PID and thread ID. The hyphens allow us to identify the individual fields, but the variable-width decimal and hexadecimal representations mean that the total length is not fixed. If I need this information for diagnostics, including the additional fields might be useful. For a general-purpose identifier, however, I would compare this approach with UUIDv4, which provides 122 random bits, a standard 16-byte binary representation and no explicit deployment metadata.

## Would hashing help?

I hashed the UTF-8 bytes of one composite string with MD5 and SHA-256. Repeating the input reproduced the digest both times. Then I kept only the first byte of SHA-256. Two distinct inputs, `1000-15-1-11` and `1000-15-1-12`, both gave `fb`. Java's 32-bit `String.hashCode()` gives a familiar example. Both `"Aa"` and `"BB"` give 2112.

Hex encoding changes how I write bytes, lossless compression lets me recover them, and hashing maps inputs into a fixed-size space. Hashing can hide the visible field layout, but guessable inputs remain testable. Cryptographic collision resistance concerns the difficulty of finding different inputs with equal digests. MD5 has known collisions. None of these transformations gives a second occurrence of the same input a new identity.

## Implementing a Snowflake-style generator

So far, the composite implementations have used strings. I was also interested in whether we could combine time and other information into a single `long`. One established approach is Snowflake, where separate groups of bits represent elapsed milliseconds, the node ID and a sequence number within the current millisecond. In my example, I use 1 January 2024 UTC as the custom epoch. With the layout below, we have approximately 69.7 years of timestamp coverage, 1,024 possible node IDs and 4,096 sequence values per node per millisecond.

![Snowflake bit positions from high to low: zero sign at 63, milliseconds at 62–22, node at 21–12, sequence at 11–0.](/assets/img/unique-id/snowflake-layout.svg)

```java
public synchronized long nextId() {
    long now = clock.getAsLong();
    if (now < EPOCH || now > EPOCH + MAX_OFFSET) {
        throw new IllegalStateException("Timestamp outside 41-bit epoch window");
    }
    if (now < lastTime) {
        throw new IllegalStateException("Clock moved backwards");
    }
    if (now == lastTime && sequence == MAX_SEQUENCE) {
        throw new IllegalStateException("Sequence exhausted for this millisecond");
    }
    sequence = now == lastTime ? sequence + 1 : 0;
    lastTime = now;
    return ((now - EPOCH) << TIMESTAMP_SHIFT) | (node << NODE_SHIFT) | sequence;
}
```

The constructor checks that the node ID fits into ten bits. I made `nextId()` synchronized because reading the clock and updating the two state fields need to happen together. Otherwise, two workers could read the same previous timestamp and generate the same sequence value. In the fixed-clock test, 16 workers each requested 256 IDs. All 4,096 were distinct, and call 4,097 failed immediately. I also verified that the failure left the state intact and that advancing the clock restarted the sequence at zero.

Two JVMs using different node IDs generated 200 distinct identifiers from 200 calls. With the same node ID, I got only 100. Restarting a generator within the same millisecond also caused its initial sequence to be repeated. For this approach to work across machines, each node ID must be assigned exclusively, and a replacement generator must recover durable state or start beyond the last timestamp used by its predecessor.

Twitter’s original implementation waits on sequence exhaustion and rejects clock rollback. Another option is to advance a logical clock, accepting timestamps ahead of the actual wall clock. For simplicity, my implementation fails immediately if the timestamp is outside the supported range, the clock moves backwards or the sequence is exhausted. It is up to the caller to handle these failures. I have not implemented distributed node allocation or state recovery after a restart; these need to be considered in a real distributed environment.

## UUID generation in Java

Java already provides a standard API for working with UUIDs. A UUID consists of 128 bits. In binary, I write the most significant `long` followed by the least significant `long` in network byte order. The familiar string representation consists of 32 hexadecimal digits and four hyphens. The binary value occupies 16 bytes, which should not be confused with the memory occupied by the Java object or string, or the storage required by a database index.

The most familiar method is probably `UUID.randomUUID()`. It uses a cryptographically strong pseudorandom generator to create a UUIDv4. Four bits are used for the version and two for the variant, leaving 122 random bits.

The other standard generation method available on JDK 21 is `UUID.nameUUIDFromBytes()`, which produces a deterministic, MD5-based UUIDv3. Java does not provide a separate namespace argument, so in my example I supplied the 16 DNS namespace bytes followed by the UTF-8 bytes of `www.example.com`. The resulting UUID, `5df41881-3aed-3515-88a7-2f4a814cf09e`, matches the example in the RFC. Supplying the same canonical bytes will produce the same UUID.

For context, v1 combines Gregorian-epoch time, a clock sequence and node fields. V6 rearranges the time fields for sorting. V5 uses SHA-1 for namespace/name mapping. V8 reserves an application-defined layout. The version describes the format. The factory and its state determine several properties an application may care about.

## UUIDv7 in JDK 26

```java
UUID id = UUID.ofEpochMillis(System.currentTimeMillis());
long epochMillis = id.getMostSignificantBits() >>> 16;
```

The factory accepts timestamps from zero to 2⁴⁸ − 1 inclusive. Passing −1 or 2⁴⁸ resulted in an `IllegalArgumentException`. Another interesting detail is that calling `id.timestamp()` on a UUIDv7 results in an `UnsupportedOperationException` in JDK 26. That method decodes UUIDv1 time. Once the version and variant are known, we can extract the UUIDv7 timestamp by shifting the most significant `long` as shown above. [JDK 26 UUID API](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/UUID.html)

![RFC bit offsets for v4 random fields and v7 millisecond, version, rand_a, variant and rand_b fields.](/assets/img/unique-id/uuid-v4-v7-layout.svg)

OpenJDK **26+35** fills 16 bytes from a shared `SecureRandom`, overwrites the first six with the supplied milliseconds and sets the version and variant. That leaves 74 random bits. RFC 9562 also permits additional ordering information, including sub-millisecond fractions and counters, in parts of those fields. [Tested release source](https://github.com/openjdk/jdk/blob/jdk-26%2B35/src/java.base/share/classes/java/util/UUID.java)

Here are three calls in generation order from the original sample. The first twelve hex digits are the timestamp.

```text
01a242e8-6d48-7fd1-ae1c-acca14b22639
01a242e8-6d48-7b54-8bf9-bea855743eb8
01a242e8-6d47-76a9-9eb3-35bc129b5568
```

The first two IDs have the same timestamp, but the second one sorts before the first. For the third call, I explicitly supplied an earlier timestamp, so it sorts before both of the previous IDs. This illustrates the difference between being sortable by timestamp and being strictly increasing in generation order. Canonical lowercase strings compared in ordinal order, or unsigned network-order bytes, group distinct UUIDv7 timestamps chronologically.

There is another detail to consider when using Java’s natural UUID ordering. `UUID.compareTo()` compares its two internal `long` values as signed numbers. In a test using timestamps 2⁴⁷ − 1 and 2⁴⁷, crossing the sign-bit boundary reversed the Java ordering relative to the string ordering. This boundary is thousands of years after 1970, so for dates we are dealing with today, ordering within the same millisecond, differences between system clocks and the comparator used by the database are much more relevant.

## Third-party Java libraries

| Choice | When I would use it |
| --- | --- |
| Standard Java UUID | Portable 16-byte ID, v3 and v4 factories, and v7 on JDK 26 |
| Java UUID Generator (JUG) | UUIDv7 on JDK 21, plus time-based, reordered and name-based strategies |
| UUID Creator | Additional UUID factories, including Unix-epoch strategies, behind one Java API |
| ULID Creator | A 26-character, lexically sortable identifier with plain and monotonic factories |
| TSID Creator | A sortable 64-bit value and a 13-character Base32 encoding |
| Snowflake-style generator | Numeric IDs with explicit ownership of node and sequence capacity |

For the executable examples, I used JUG 5.2.0, ULID Creator 5.2.4 and TSID Creator 5.2.6. In the JUG example, I created one epoch-random generator and called `generate()`. This generator refreshes the random suffix for each call. JUG also provides an epoch generator with incrementing entropy, which handles multiple calls in the same millisecond differently.

ULID has a similar time-based structure, with 48 bits of Unix time followed by an 80-bit suffix. I tested a monotonic factory with a fixed clock and verified that it returned consecutive suffixes. In ULID Creator 5.2.4, if the clock moves backwards by less than ten seconds, the factory continues along the increment path. With a larger backwards step, it can start again at an earlier timestamp.

In TSID Creator 5.2.6 I assigned node 7, with 10 node bits and 12 counter bits beneath 42 time bits relative to 2020. When I started at sequence 4,095 and kept the clock still, the next call carried into the next logical millisecond. Both the random starting counter and the last logical time are factory state. A new process has to address node ownership and the previous time range again.

## What does it cost to generate an identifier?

Having looked at the different implementations, I also wanted to understand the cost of generating these identifiers. I ran the benchmarks on an Apple M5 using OpenJDK 26+35 and JMH 1.37. At the start of each run, the Mac reported that it was running on battery power with low-power mode disabled. The processor has two types of cores, and I did not control thread placement, operating frequency or other system activity.

Each full trial had three fresh JVMs, five one-second warm-up iterations and five one-second measurement iterations per fork. The numbers below are means with JMH's reported 99.9% error. The GC profiler gives normalized allocation in bytes per operation. I show allocation errors of at least half a byte in the tables. The original 200 ms samples were useful for checking the harness, but some intervals spanned several times their mean. The tables here use the longer trials. [Raw CSVs, configuration and full tables](https://github.com/dmarkov20/engineering-examples/blob/main/java/unique-id/results/jdk26-revision2/summary.md)

First, I measured the generation of identifiers in their Java object representation, without converting them to strings. These four factories return UUID or ULID objects.

<!-- jmh-values -->

| Returned value | ns/op, 1 worker | B/op |
| --- | ---: | ---: |
| UUIDv4 | 95.0 ± 3.7 | 128 |
| JDK UUIDv7 | 105 ± 1.0 | 128 |
| JUG UUIDv7 | 82.9 ± 0.14 | 84 |
| ULID | 95.0 ± 9.8 | 116 |

For the eight-byte TSID I also measured the call that unwraps the result to a primitive long. It took 16.2 ± 0.21 ns/op and allocated <0.01 B/op at one worker.

<!-- /jmh-values -->

In the next experiment, I measured the cost of generating the complete string representation of an identifier. This includes obtaining the timestamp, generating a random value or updating a counter, and converting the values into a string, depending on the implementation.

Character count, UTF-8 size and allocated bytes are different measurements. All the strings here are ASCII, so one character occupies one UTF-8 byte. UUID takes 36 characters, ULID 26 and TSID 13. A composite can vary in length even within one thread when leading zeroes in the random suffix are omitted or the counter gains a digit.

<!-- jmh-text -->

| Complete string | ns/op, 1 worker | B/op |
| --- | ---: | ---: |
| Time + random | 34.0 ± 0.67 | 148 |
| Time + PID + random | 37.0 ± 1.2 | 156 |
| Time + PID + thread + random | 42.3 ± 1.5 | 156 |
| Time + PID + thread + counter | 30.6 ± 0.32 | 104 |
| UUIDv4 text | 98.7 ± 0.98 | 187 ± 17 |
| JDK UUIDv7 text | 112 ± 0.91 | 187 ± 17 |
| JUG UUIDv7 text | 88.5 ± 2.3 | 132 |
| ULID text | 123 ± 20 | 260 |
| TSID text | 25.4 ± 0.29 | 104 |

<!-- /jmh-text -->

With one worker, adding the cached PID and thread ID increased the generation time from about 34 to 42 ns/op and allocation from 148 to 156 B/op. These measurements include reading the clock, obtaining metadata, converting numbers and constructing the string. The PID is cached. The counter variant allocated about 104 B/op in that trial, although its decimal suffix grows as the shared sequence advances. In a fresh JVM, the 1,000-call length sample ranged from 28–30 characters for timestamp plus random to 35–38 for all four random-composite fields. The counter strings were 23–26 characters in that short run.

Formatting pre-generated values in a rotating set of 256 inputs took about 5.7 ns/op for UUID, 12.6 for ULID and 9.4 for TSID. Each tested formatter builds the characters on the call. Separately compiled generation and formatting scores needn't add up to the end-to-end result.

I also measured complete string generation in JMH throughput mode. With one worker, the full counter implementation produced 32.3 ± 1.3 million strings/s, compared with 23.6 ± 1.1 for the full random implementation. At four workers the situation was different: the counter reached 26.9 ± 3.2 million strings/s, the full random variant 56.9 ± 8.1 and timestamp plus random 58.8 ± 4.7. The reported intervals for all three random variants were above the counter’s at four workers. This is consistent with the effect of sharing a single atomic counter, although the measurements include the entire string generation operation.

At eight workers, the counter variant reached 17.0 ± 2.2 million strings/s, and its reported interval overlapped those of all three random variants. I repeated the random variants using four forks and six two-second measurement iterations per fork. Timestamp plus random reached 21.1 ± 9.3 million strings/s, adding the PID gave 16.4 ± 5.3, and including the thread ID gave 23.0 ± 9.0. Even with the longer configuration, I could not conclude that one random implementation was faster than the others. For the comparison with the counter at eight workers, I used the original run.

To look more closely at shared state, I compared four methods that all return a primitive long. Throughput below is the total across all workers. The random sources produce draws, while the atomic counter must hand out distinct sequence values from one state.

<!-- jmh-scale -->

| Numeric generator | 1 worker, M ops/s | 8 workers, M ops/s |
| --- | ---: | ---: |
| AtomicLong | 612 ± 7.8 | 45.2 ± 5.6 |
| Shared Random | 92.8 ± 1.1 | 2.2 ± 1.0 |
| ThreadLocalRandom | 467 ± 4.3 | 3,022 ± 80 |
| Per-thread SplittableRandom | 1,392 ± 37 | 5,970 ± 220 |

<!-- /jmh-scale -->

![Workers updating one shared AtomicLong compared with workers updating separate random-generator state.](/assets/img/unique-id/shared-vs-thread-local.svg)

![Aggregate throughput for AtomicLong, shared Random and ThreadLocalRandom at one, two, four and eight threads, with JMH uncertainty bars.](/assets/img/unique-id/benchmark-scalability.svg)

The difference between the results for the shared counter and the thread-local random generator is quite noticeable. When increasing the number of workers from one to eight, the throughput of `AtomicLong` fell from approximately 612 to 45 million IDs/s, while `ThreadLocalRandom` increased from around 467 to 3,020 million draws/s. The shared `Random` instance also showed a decrease in throughput.

With an atomic counter, all workers need to update the same memory location. With per-thread random state, each worker can advance its own generator without competing for the same state. Other factors, including cache coherence, synchronization and scheduling across the M5’s two core types, can also influence the results. The benchmarks do not measure the individual contribution of each of these factors.

The separate Snowflake benchmark advances a simulated millisecond after every 4,096 calls. It measures synchronization and encoding without saturating a real tick. The layout still permits 4,096 IDs per real millisecond per node. These trials exclude network transfer and storage. To assess a database key, I would also measure inserts with the intended index and comparator.

## Which identifier would I use?

| Approach | Uniqueness model and coordination | Ordering and typical use |
| --- | --- | --- |
| Atomic counter | One non-repeating shared sequence | Local allocation order for in-memory work |
| Composite | Equal prefixes rely on the suffix | Exposed time and worker metadata for diagnostics |
| Random | Independent draws, width chosen for volume | Opaque keys without time order |
| UUIDv4 | 122 random bits, no node registry | General application IDs |
| JDK UUIDv7 | 74 random bits per millisecond | Time-grouped keys when creation time can be public |
| ULID | Ordinary random suffix or factory-local monotonic state | Sortable 26-character text |
| Snowflake | Exclusive node, sufficient capacity and restart protection | Sortable 64-bit keys |
| TSID | Coordinated node, factory counter and logical time | Compact sortable numeric or Base32 keys |

When choosing between these approaches, I would first consider whether ordering is required. An identifier can be sortable by timestamp without being strictly monotonic within the same millisecond. Locally monotonic generators cannot establish a global event order across machines either. If I need an eight-byte identifier, I have fewer bits available for the timestamp, node ID and suffix. I would accept the additional operational requirements if the storage or interchange constraints justified them.

If the identifier is going to be used as a database key, I would still enforce uniqueness at the database level. In the case of a duplicate random key for a new record, it might be appropriate to generate another value. With a deterministic name-based identifier, however, the same value might indicate that we are referring to the same record. For a bearer credential, I would use a secret generated specifically for that purpose using a cryptographic source. A public identifier, even if it is difficult to predict, should not replace the application’s access checks.

## Conclusion

Coming back to the original idea of combining a timestamp, PID, thread ID and a random value, the experiments showed that each of these fields can help distinguish certain generation contexts. The timestamp separates calls made in different milliseconds, the PID distinguished the two live JVMs in my experiment, and the thread ID was useful when different threads shared the same timestamp and PID. However, when I supplied the same prefix and replayed the same suffix in two JVMs, the resulting identifiers were identical.

I would include this metadata if I needed information about the context in which the identifier was generated. It reduces the number of calls that can potentially collide, but we should not forget that the same metadata can appear again on another machine or after a restart.

For a local in-memory sequence, a shared atomic counter is sufficient if all callers use the same state and it is not reset or allowed to complete a full cycle. When identifiers need to be generated independently by different processes or machines, I would usually start with a standard UUID. Its random component gives us a quantifiable probability of collision under the relevant assumptions. As the `Random` example also showed, combining more output bits from a generator does not necessarily give us additional entropy.

If I need identifiers that can be sorted by their creation timestamps, UUIDv7 gives me that possibility without having to assign node IDs, although it does not guarantee strict generation order. If I also need a compact eight-byte representation, I would consider Snowflake or TSID, provided that I can coordinate node ownership and handle sequence and clock state across restarts.

For me, the main result of this investigation is that before implementing a unique identifier generator, it is worth spending some time defining what kind of uniqueness the application actually requires. In many cases, an existing implementation already provides what is needed.

## References

- [Runnable examples and JDK requirements](https://github.com/dmarkov20/engineering-examples/tree/main/java/unique-id), [detailed identifier comparison](https://github.com/dmarkov20/engineering-examples/blob/main/java/unique-id/docs/identifier-comparison.md) and [final validation](https://github.com/dmarkov20/engineering-examples/blob/main/java/unique-id/results/validation.md).
- [RFC 9562, UUID formats and test vectors](https://www.rfc-editor.org/rfc/rfc9562.html), Java UUID APIs for [JDK 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/UUID.html), [JDK 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/UUID.html) and [JDK 26](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/UUID.html), and the [JDK 26 release notes](https://www.oracle.com/java/technologies/javase/26-relnote-issues.html).
- Java's [time sources](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/System.html), [thread identities](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html), [process handles](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ProcessHandle.html), [AtomicLong](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html) and [LongAdder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html). See also [Linux PID namespaces](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html).
- Java's [Random](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Random.html), [RandomGenerator](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/random/RandomGenerator.html), [ThreadLocalRandom](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadLocalRandom.html), [SplittableRandom](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SplittableRandom.html) and [SecureRandom](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/SecureRandom.html). [IETF guidance on MD5](https://www.rfc-editor.org/rfc/rfc6151.html).
- [JUG and supported UUID versions](https://github.com/cowtowncoder/java-uuid-generator), [UUID Creator](https://github.com/f4b6a3/uuid-creator), [ULID specification](https://github.com/ulid/spec), [ULID Creator](https://github.com/f4b6a3/ulid-creator) and [TSID Creator](https://github.com/f4b6a3/tsid-creator).
- [Twitter's original Snowflake worker](https://github.com/twitter-archive/snowflake/blob/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala), [Sonyflake's machine-ID configuration](https://github.com/sony/sonyflake), [OpenJDK JMH](https://github.com/openjdk/jmh) and [database uniqueness constraints](https://www.postgresql.org/docs/current/ddl-constraints.html).
