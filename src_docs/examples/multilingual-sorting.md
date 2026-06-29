# Multilingual Sorting

This example shows how to sort text correctly for different languages using `uicu.collate`.

## The problem with Python's default sort

Python sorts strings byte-by-byte, which does not match how speakers of most languages expect their alphabets to be ordered.

```python
# Wrong: ä sorts after z in byte order
words = ["Zebra", "Äpfel", "apple"]
print(sorted(words))  # ['Zebra', 'apple', 'Äpfel'] — incorrect for German
```

## Correct German sorting

```python
from uicu import Collator

collator = Collator("de")          # German locale
words = ["Zebra", "Äpfel", "apple"]
print(sorted(words, key=collator.sort_key))
# ['Äpfel', 'apple', 'Zebra'] — ä treated as a after z in German
```

## Swedish vs. German

Swedish and German both use ä, ö, ü but sort them differently:

```python
words = ["ö", "z", "a"]

de = Collator("de")
sv = Collator("sv")

print(sorted(words, key=de.sort_key))  # German: ['a', 'ö', 'z']
print(sorted(words, key=sv.sort_key))  # Swedish: ['a', 'z', 'ö']
```

## Case-insensitive sorting

```python
collator = Collator("en", strength="secondary")
words = ["banana", "Apple", "cherry"]
print(sorted(words, key=collator.sort_key))
# ['Apple', 'banana', 'cherry']
```

## Numeric sort order

```python
collator = Collator("en", numeric=True)
items = ["item10", "item2", "item1"]
print(sorted(items, key=collator.sort_key))
# ['item1', 'item2', 'item10']
```

## Using `sort()` convenience function

```python
from uicu import sort

result = sort(["café", "bar", "Bär"], locale="de")
```
