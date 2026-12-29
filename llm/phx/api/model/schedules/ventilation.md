# ventilation

PHX Fresh-Air Ventilation Utilization Schedule.

**Source**: `PHX/ventilation.py`

---

## Vent_OperatingPeriod

A single ventilation operating period with duration and fan speed.

---

## Vent_UtilPeriods

Collection of four ventilation operating periods at descending speed levels.

### Methods

#### force_max_hours(_max_hours, _tol)

Round the periods and give high speed the rest, so that together they are the maximum hours.

| Arg | Type | Description |
|-----|------|-------------|
| `_max_hours` | — | Total daily hours of the four periods. Default: 24.0. |
| `_tol` | — | Rounding precision (decimal places). Default: 2. |

---

## PhxScheduleVentilation

Fresh-air ventilation utilization schedule with multi-speed operating periods.

### Methods

#### force_max_utilization_hours(_max_hours, _tol)

Round the periods and give high speed the rest. See 'Vent_UtilPeriods.force_max_hours'.

| Arg | Type | Description |
|-----|------|-------------|
| `_max_hours` | — | — |
| `_tol` | — | — |

---
