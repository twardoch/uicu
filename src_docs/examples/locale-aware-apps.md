# Locale-Aware Applications

Building applications that adapt to user locale with `uicu.locale` and `uicu.format`.

## Detecting the default locale

```python
from uicu import get_default_locale

locale = get_default_locale()
print(locale.language)   # e.g. "en"
print(locale.country)    # e.g. "US"
print(locale.display_name)  # e.g. "English (United States)"
```

## Listing available locales

```python
from uicu import get_available_locales

locales = get_available_locales()
print(len(locales))  # 800+
```

## Locale-aware date formatting

```python
from uicu import DateTimeFormatter
from datetime import datetime

dt = datetime(2024, 3, 15, 14, 30)

for locale_id in ["en-US", "de-DE", "ja-JP", "ar-SA"]:
    fmt = DateTimeFormatter(locale=locale_id, date_style="long", time_style="short")
    print(f"{locale_id}: {fmt.format(dt)}")
# en-US: March 15, 2024 at 2:30 PM
# de-DE: 15. März 2024 um 14:30
# ja-JP: 2024年3月15日 14:30
# ar-SA: ١٥ مارس ٢٠٢٤ في ٢:٣٠ م
```

## Building a locale-aware sort for a web API

```python
from uicu import Collator

def sort_results(items: list[str], accept_language: str) -> list[str]:
    """Sort search results according to the user's Accept-Language header."""
    locale = accept_language.split(",")[0].strip().split(";")[0]
    try:
        collator = Collator(locale)
    except Exception:
        collator = Collator("en")
    return sorted(items, key=collator.sort_key)
```

## Displaying locale names in multiple languages

```python
from uicu import Locale

target = Locale("zh-Hant-TW")  # Traditional Chinese, Taiwan

for display_locale in ["en", "zh", "de", "ja"]:
    dl = Locale(display_locale)
    print(f"{display_locale}: {target.get_display_name(dl)}")
# en: Chinese (Traditional, Taiwan)
# zh: 中文（繁體，台灣）
# de: Chinesisch (Traditionell, Taiwan)
# ja: 中国語（繁体字、台湾）
```

## Handling right-to-left text

```python
from uicu import Locale

locale = Locale("ar")
print(locale.is_right_to_left())  # True

locale = Locale("en")
print(locale.is_right_to_left())  # False
```
