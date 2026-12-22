# read_only

Make a Honeybee-PH object, and everything it holds, read-only so many HB Rooms can share it.

**Source**: `honeybee_ph_utils/read_only.py`

---

## ReadOnlyError

Raised on any attempt to change a read-only object, list or dict.

**Inherits from**: `AttributeError`

---

## Freezable

Mixin for classes whose instances can be made read-only with make_read_only().

---

## ReadOnlyList

A list that refuses changes. copy() and deepcopy() return an editable plain list.

**Inherits from**: `list`

### Methods

#### copy()

---

## ReadOnlyDict

A dict that refuses changes. copy() and deepcopy() return an editable plain dict.

**Inherits from**: `dict`

### Methods

#### copy()

---
