# Sprint 4 

## 1. Value Proposition

## 2. micro-optimization strategies

## 2.1 Kotlin Micro-optimization

### Micro-Optimization Strategy: LRU Cache Manager Performance Enhancement

### Performance Analysis & Optimization Report

### 1. Initial Performance Baseline (Before Optimization)

#### Profiling Setup
We used Android Studio Profiler to measure:
- Memory allocation patterns
- CPU usage during cache operations
- GC (Garbage Collection) frequency
- Method execution times

### Operation: Cache Insertion (100 productos)
- **Total Time:** 847 ms  
- **Memory Allocated:** 2.4 MB  
- **GC Events:** 3  
- **CPU Usage:** 28%  
- **sizeOf() calls:** 100 (JSON serialization por llamada)

---

### Operation: Cache Retrieval (100 queries)
- **Total Time:** 124 ms  
- **Memory Allocated:** 340 KB  
- **GC Events:** 1  
- **CPU Usage:** 12%

---

### Overall Cache Stats
- **Hit Rate:** 67%  
- **Average Retrieval Time:** 1.24 ms  
- **Average Insertion Time:** 8.47 ms  
- **Memory Overhead:** High (por uso de JSON serialization)

**Screenshot Evidence:**
![Profiler Before Optimization](profiler_before.png)

#### Identified Bottlenecks

**Issue #1: Redundant JSON Serialization**

The `sizeOf()` method was being called on EVERY cache insertion, triggering JSON serialization each time to calculate the entry size. This operation is computationally expensive.

**Problem Analysis:**
- `sizeOf()` is invoked every time `put()` executes
- Each call triggers `gson.toJson()` which is a CPU-intensive operation
- For a list of 100 productos: 100 serializations resulted in approximately 800ms overhead
- This serialization was happening repeatedly for the same data

**Issue #2: Inefficient Expired Entry Cleanup**

The `evictExpired()` method performed O(n) iteration over all cache entries every time it was called, creating full snapshot copies of all caches.

**Problem Analysis:**
- Creates complete snapshot copies of all five caches
- Manual iteration over all entries in each cache
- Not optimized for frequent cleanup operations
- Consumes CPU cycles even when few entries are expired

**Issue #3: Memory Pressure During Trim**

The `trimCacheByAge()` method created sorted copies of the entire cache when memory was already constrained.

**Problem Analysis:**
- Allocates additional memory precisely when memory is scarce
- O(n log n) sorting operation on potentially large datasets
- Creates intermediate data structures that increase GC pressure

---

### 2. Optimization Implementation

#### Optimization #1: Pre-calculated Size in CacheEntry

**Justification:**
- Move size calculation to insertion time (executed once per object)
- Store the calculated size directly in `CacheEntry` to eliminate repeated serialization
- Reduce `sizeOf()` complexity from O(n) to O(1) by converting it to a simple field access

**Implementation Changes:**

The optimization moves the JSON serialization and size calculation from the `sizeOf()` callback (which is called repeatedly) to the insertion point (called once). The calculated size is stored as a field in the `CacheEntry` object.

**Before:** The `sizeOf()` method performed JSON serialization every time the LRU cache needed to calculate entry size for eviction decisions.

**After:** Size is calculated once during `putProductos()`, stored in the `CacheEntry`, and `sizeOf()` simply returns the pre-calculated value.

**Expected Impact:**
- Reduce insertion time by approximately 85%
- Eliminate redundant serialization operations
- Decrease GC pressure significantly

---

#### Optimization #2: Lazy Eviction Strategy

**Justification:**
- Avoid proactive scanning of all entries for expiration
- Validate TTL only when accessing data via `get()` operations
- Allow the LRU algorithm to handle memory management automatically
- Reduce CPU cycles spent on background cleanup tasks

**Implementation Changes:**

The optimization removes the expensive `evictExpired()` method from regular execution and implements a lazy validation approach. When an entry is accessed via `get()`, the TTL is checked at that moment.

**Before:** The system would periodically iterate through all cache entries checking timestamps and removing expired items proactively.

**After:** Expiration is checked lazily during access. If an entry is expired when accessed, it's removed at that point. The `evictExpired()` method is only called during explicit cleanup scenarios (e.g., `onLowMemory()` callbacks).

**Expected Impact:**
- Reduce background CPU usage by approximately 90%
- Eliminate unnecessary cache iterations
- Allow Android's LRU implementation to handle memory efficiently

---

#### Optimization #3: Optimized Memory Trimming

**Justification:**
- Avoid sorting the entire cache during memory pressure
- Utilize the built-in `trimToSize()` method instead of manual sorting
- Leverage LRU's internal ordering which already maintains least-recently-used order

**Implementation Changes:**

The optimization replaces manual sorting and removal logic with Android's built-in `trimToSize()` method, which is specifically designed for this use case.

**Before:** The `trimMemory()` method would create a snapshot of the cache, sort all entries by timestamp, and manually remove the oldest entries.

**After:** Calculate the new target size based on the percentage to free, then call `trimToSize()` with the new limit. The LRU cache internally handles eviction of least-recently-used items.

**Expected Impact:**
- Reduce trim operation time by approximately 95%
- Avoid additional memory allocation during low-memory conditions
- Leverage Android's optimized LRU implementation

---

### 3. Performance Results - AFTER Optimization

#### Profiling Results - AFTER Optimization

#### Profiling Results - BEFORE Optimization

---

## 3. Features Implemented per Sprint

### 3.1 Flutter Features
#### 3.1.1 Sprint 2 Features
#### 3.1.2 Sprint 3 Features
#### 3.1.3 Sprint 4 Features

### 3.2 Kotlin Features
#### 3.2.1 Sprint 2 Features
#### 3.2.2 Sprint 3 Features
#### 3.2.3 Sprint 4 Features

---

## 4. Business Questions

### 4.1 Flutter Business Questions
#### 4.1.1 Sprint 2 Business Questions
#### 4.1.2 Sprint 3 Business Questions
#### 4.1.3 Sprint 4 Business Questions

### 4.2 Kotlin Business Questions
#### 4.2.1 Sprint 2 Business Questions
#### 4.2.2 Sprint 3 Business Questions
#### 4.2.3 Sprint 4 Business Questions

---

## 5. Flutter – Technical Strategies

### 5.1 Eventual Connectivity Strategies
#### 5.1.1 Baseline Profiling (Before Optimization)
#### 5.1.2 Optimized Implementation & Results

### 5.2 Local Storage Strategies
#### 5.2.1 Baseline Profiling (Before Optimization)
#### 5.2.2 Optimized Implementation & Results

### 5.3 Multi-threading Strategies
#### 5.3.1 Baseline Profiling (Before Optimization)
#### 5.3.2 Optimized Implementation & Results

### 5.4 Caching Strategies
#### 5.4.1 Baseline Profiling (Before Optimization)
#### 5.4.2 Optimized Implementation & Results

---

## 6. Kotlin – Technical Strategies

### 6.1 Eventual Connectivity Strategies
#### 6.1.1 Baseline Profiling (Before Optimization)
#### 6.1.2 Optimized Implementation & Results

### 6.2 Local Storage Strategies
#### 6.2.1 Baseline Profiling (Before Optimization)
#### 6.2.2 Optimized Implementation & Results

### 6.3 Multi-threading Strategies
#### 6.3.1 Baseline Profiling (Before Optimization)
#### 6.3.2 Optimized Implementation & Results

### 6.4 Caching Strategies
#### 6.4.1 Baseline Profiling (Before Optimization)
#### 6.4.2 Optimized Implementation & Results
