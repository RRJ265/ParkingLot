# ParkingLot

An object-oriented **low-level design (LLD)** of a multi-floor parking lot system, written in Kotlin. It is a classic design interview problem, modelled with interfaces, factories and strategies.

> **Status:** design skeleton. The class structure and contracts are in place; many method bodies are still `TODO()` stubs.

## Why this project matters

Low-level design interviews test whether you can turn vague requirements into clean abstractions. This repo shows that process: requirements first (see [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)), then a structure that keeps each concern separate and easy to extend.

## Requirements covered

- Multiple floors and multiple entry and exit panels.
- Ticket issued at entry, fee paid at exit, at an attendant portal, or at a customer info portal on each floor.
- Payment by cash or credit card.
- Several slot types: compact, large, bike, handicapped and electric (with a charging panel).
- Several vehicle types: car, bike, van and truck.
- A display board per floor showing free slots by type, and a full-lot message at the entrance.
- Per-hour fee model (for example $4 for the first hour, $3.5 for the next two, $2.5 after that).

## Design

| Pattern | Where | Purpose |
| --- | --- | --- |
| **Factory** | `factory/` (`SlotFactory`, `FloorFactory`, `PanelFactory`, `PortalFactory`, `PaymentFactory`, `FeesFactory`, ...) | Creates objects without callers knowing the concrete class. |
| **Strategy** | `strategy/` (`Payment` with `Cash` and `Credit`, `Scan` by ticket or vehicle number, per-slot-type `SlotStrategy`, fees) | Swaps behaviour such as payment method or ticket lookup without changing the callers. |
| **Interface segregation** | `provider/Services.kt` (`SlotService`, `LotService`, `PanelService`, `PortalService`, `AdminService`, ...) | Small, focused contracts instead of one large interface. |
| **Inheritance** | `ParkingSlot` and its subclasses | Slot types share behaviour and differ only where needed. `ElectricParkingSlot` adds an `ElectricPanel`. |

### Main classes

- `ParkingLot` owns floors, entry and exit panels and the attendant portal.
- `ParkingFloor` owns slots, a display board and a customer portal.
- `ParkingSlot` is the base class for `Compact`, `Large`, `Bike`, `HandiCapped` and `Electric` slots.
- `ParkingTicket` records the slot, floor, issue time and paid status, and asks a fees service for the amount.
- `Vehicle` has a type of `CAR`, `BIKE`, `VAN` or `TRUCK`.

## Known gaps and next steps

- Implement the `TODO()` bodies (slot assignment, fee calculation, payment).
- Add unit tests for fee calculation and slot allocation.
- `Vehicle.vehicleNumber` is typed as `Double`; a `String` fits plate numbers better.
- `ParkingLot.isFull()` and the `panels` list need a second look (the list is declared `lateinit` and used before it is created).

## Tech

Kotlin, Android project structure (min SDK 21). The logic is plain Kotlin and does not depend on Android APIs.

