# Text Processing

Real-world text processing tasks combining segmentation, collation, and transliteration.

## Counting grapheme clusters

A grapheme cluster is what a user perceives as a single character — an emoji with a skin-tone modifier, a base letter plus combining accent, etc. Python's `len()` counts code points, not graphemes.

```python
from uicu import graphemes

text = "👩‍💻"           # woman technologist — one grapheme, multiple code points
print(len(text))            # 4  (wrong for display purposes)
print(len(graphemes(text))) # 1  (correct)
```

## Word boundary detection

```python
from uicu import words

text = "Don't stop — keep going."
for word in words(text, locale="en"):
    print(repr(word))
# "Don't"  "stop"  "keep"  "going"
# Contractions kept together; punctuation excluded
```

## Sentence splitting

```python
from uicu import sentences

para = "Dr. Smith went to Washington. She loved it there! Did you know?"
for sent in sentences(para, locale="en"):
    print(repr(sent))
# "Dr. Smith went to Washington."  "She loved it there!"  "Did you know?"
```

## Line-break opportunities for text layout

```python
from uicu import line_break_opportunities

text = "Unicode line breaking"
breaks = line_break_opportunities(text)
# Returns positions where wrapping is legal
```

## Stripping accents for search normalization

```python
from uicu import transliterate

def normalize_for_search(text: str) -> str:
    """Remove diacritics so 'café' matches 'cafe'."""
    return transliterate(text, "NFD; [:Mn:] Remove; NFC")

print(normalize_for_search("Héllo wörld"))  # "Hello world"
```

## Processing multilingual data

```python
from uicu import Collator, graphemes, transliterate

entries = ["Москва", "München", "東京", "Cairo"]

# Transliterate all to Latin for uniform display
latin = [transliterate(e, "Any-Latin") for e in entries]

# Sort transliterated forms
collator = Collator("en")
sorted_entries = sorted(zip(latin, entries), key=lambda x: collator.sort_key(x[0]))
for latin_form, original in sorted_entries:
    print(f"{original} ({latin_form})")
```
