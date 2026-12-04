# Swara Sandhi Vichheda

**A deterministic, script-independent Sanskrit NLP engine for dictionary-constrained Swara Sandhi splitting.**

[Live Demo](https://sandhi-vichheda.onrender.com/)

## Overview

Swara Sandhi Vichheda is a rule-based NLP system that identifies valid constituent words within joined Sanskrit words. It uses Paninian grammatical rules, numerical varna representation and an incremental dual-trie dictionary architecture to identify and validate candidate splits.

The system is designed around a numerical representation of varnas, separating script-specific processing from the core splitting algorithm.

## Key Features

- Algorithmic Devanagari Varna Vichheda and numerical encoding/decoding.
- Reverse mapping of Paninian Swara Sandhi rules.
- Script-independent numerical representation for the core algorithm.
- Forward and Reversed Trie-based dictionary structures.
- Augmented trie nodes with `wordsOf1` sets for efficient candidate completion checks.
- Incremental prefix and suffix traversal.
- Dictionary-constrained validation of candidate splits.
- C++ implementation with a deployed web interface.

## Algorithm Architecture

### 1. Input Processing and Varna Vichheda

The input Devanagari word is decomposed into its underlying varna sequence. This requires processing the script's orthographic structure, including consonants, halants, vowel signs and inherent vowels.

### 2. Numerical Representation

The resulting varna sequence is mapped to integer identifiers. This allows the core algorithm to operate on numerical arrays rather than directly processing Unicode strings.

The encoding and decoding layers are separated from the core splitting logic, allowing additional script representations to be supported through their own conversion layers.

### 3. Reverse Sandhi Rule Mapping

Paninian Swara Sandhi rules are represented in a hash-based mapping. Each resulting varna is associated with possible original varna combinations.

Wildcard representation is used for transformations in which one component remains unaffected. Transformations with a different output structure are handled separately.

### 4. Incremental Dual-Trie Dictionary Validation

The dictionary is represented using two complementary data structures:

- **Forward Trie:** Maintains the prefix traversal.
- **Reversed Trie:** Maintains suffix traversal and uses parent links to support backward movement.

Both structures use augmented `wordsOf1` sets to store possible varna completions.

Rather than repeatedly reconstructing and searching candidate words, the algorithm advances its prefix and suffix pointers incrementally. Candidate transformations are checked against the corresponding completion sets.

### 5. Output Reconstruction

Once a valid split is found, the resulting numerical varna sequences are decoded into Devanagari words.

## Complexity Analysis

Let `n` denote the number of varnas in the input word and `N` the total number of varnas stored across the dictionary.

- Dictionary construction: O(N).
- Query processing: O(n), under a fixed alphabet, bounded rule alternatives and expected constant-time hash/set lookup assumptions.

The incremental traversal avoids repeatedly searching candidate prefixes and suffixes from the trie roots.

## Dataset and Validation

The algorithm was evaluated on 295 joined-word test cases using a dictionary-backed dataset containing joined and constituent words.

The test cases exercise the supported Swara Sandhi transformations and verify candidate splits against dictionary membership.

The system is dictionary-dependent: a constituent word absent from the dictionary cannot be validated.

## Dictionary Dependency and Scope

The algorithm validates candidate splits using a predefined dictionary stored in Forward and Reversed Tries. Both constituent words must be represented in the dictionary for a candidate split to be accepted.

Consequently, a linguistically valid Sandhi Vichheda may not be returned if either constituent word is absent from the supplied dictionary. An unsuccessful query therefore does not necessarily imply that the input has no valid grammatical split.

The current implementation focuses on Swara Sandhi, supports two-word decomposition, and returns the first valid split encountered during traversal rather than enumerating all possible segmentations.

## Project Structure

- `core/` — Numerical representation, Sandhi engine and storage management.
- `data/` — Word datasets.
- `populate/` — Dictionary population and testing utilities.
- `query/` — Word-splitting query program.
- `server/` — HTTP server and application entry point.
- `storage/` — Persistent dictionary data.
- `web/` — Frontend interface.
- `Dockerfile` — Container configuration.

## Current Scope and Future Work

The current implementation focuses on Swara Sandhi and returns the first valid two-word split.

Potential extensions include:

- Generalising the candidate window to support transformations spanning multiple varnas.
- Extending the rule system to additional Sandhi categories.
- Returning multiple valid segmentations and supporting splits into more than two words.
- Supporting Roman, Grantha and other script representations through independent conversion layers.
- Expanding the dictionary and supporting incremental dictionary updates.

## Technology

**C++ | Data Structures & Algorithms | Tries | Hashing | NLP | Unicode Processing**
