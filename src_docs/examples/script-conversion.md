# Script Conversion

Converting text between writing systems using `uicu.translit`.

## What is transliteration?

Transliteration maps characters from one script to another based on phonetic equivalence, not meaning. "Москва" → "Moskva" is transliteration; "Москва" → "Moscow" is translation.

ICU ships over 200 ready-made transforms. UICU makes them available via `transliterate()`.

## Available transforms

```python
from uicu import get_available_transforms

transforms = get_available_transforms()
# Returns list of all transform IDs such as:
# "Russian-Latin/BGN", "Greek-Latin", "Arabic-Latin", "Hiragana-Katakana", ...
```

## Cyrillic to Latin

```python
from uicu import transliterate

# Russian BGN/PCGN romanization
print(transliterate("Москва", "Russian-Latin/BGN"))   # Moskva
print(transliterate("Санкт-Петербург", "Russian-Latin/BGN"))  # Sankt-Peterburg

# Generic Any-Latin catches many scripts at once
print(transliterate("Москва", "Any-Latin"))  # Moskva
```

## Greek to Latin

```python
print(transliterate("Αθήνα", "Greek-Latin"))      # Athína
print(transliterate("Θεσσαλονίκη", "Greek-Latin"))  # Thessaloníki
```

## Arabic to Latin

```python
print(transliterate("القاهرة", "Arabic-Latin"))   # Al-Qāhirah
```

## Japanese scripts

```python
# Hiragana ↔ Katakana
print(transliterate("こんにちは", "Hiragana-Katakana"))  # コンニチハ
print(transliterate("コンニチハ", "Katakana-Hiragana"))  # こんにちは

# Any Japanese to Latin (romaji)
print(transliterate("東京", "Any-Latin"))  # Tōkyō
```

## Removing accents

```python
# NFD decomposes, [:Mn:] Remove strips combining marks, NFC recomposes
print(transliterate("café naïve résumé", "NFD; [:Mn:] Remove; NFC"))
# cafe naive resume
```

## Chaining transforms

```python
from uicu import Transliterator

# Cyrillic → Latin → lowercase
t = Transliterator("Russian-Latin/BGN; Lower")
print(t.transliterate("Москва"))  # moskva
```

## Inverse transforms

```python
from uicu import Transliterator

t = Transliterator("Latin-Greek", inverse=True)
print(t.transliterate("Athína"))  # Αθίνα
```
