# refusal

The error for a source model that PHX cannot convert.

**Source**: `PHX/refusal.py`

---

## ModelRefusedError

Raised when a source model has to be changed before PHX can convert it.

**Inherits from**: `ValueError`

---

## UnsupportedMaterialError

Raised for a layer whose Honeybee material type PHX cannot convert.

**Inherits from**: `ModelRefusedError`, `TypeError`

---
