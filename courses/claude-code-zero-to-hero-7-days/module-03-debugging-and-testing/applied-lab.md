# Applied Lab 3 — Debug & Cover

## Overview

You'll take a broken Python application, use Claude Code to diagnose and fix the bugs, then add comprehensive test coverage so the same class of bugs can't slip through undetected in the future.

**What you'll work with:** A simple inventory management service with three planted bugs of different types — a logic error, a null safety issue, and an off-by-one error.

**Estimated time:** 45–60 minutes

**What you'll produce:** A working, tested inventory service with 100% coverage of the fixed code paths.

---

## Setup (5 minutes)

```bash
mkdir inventory-debug-lab
cd inventory-debug-lab
git init
pip install pytest
```

Create `inventory.py` with the following buggy code (read it but don't fix the bugs manually — that's Claude's job):

```python
from datetime import datetime
from typing import Optional

class InventoryItem:
    def __init__(self, name: str, quantity: int, price: float):
        self.name = name
        self.quantity = quantity
        self.price = price
        self.created_at = datetime.utcnow()

class Inventory:
    def __init__(self):
        self.items: dict[str, InventoryItem] = {}

    def add_item(self, name: str, quantity: int, price: float) -> InventoryItem:
        if name in self.items:
            # BUG 1 (Logic): Should ADD to existing quantity, not replace it
            self.items[name].quantity = quantity
        else:
            self.items[name] = InventoryItem(name, quantity, price)
        return self.items[name]

    def remove_item(self, name: str, quantity: int) -> int:
        if name not in self.items:
            raise KeyError(f"Item '{name}' not found in inventory")
        item = self.items[name]
        # BUG 2 (Off-by-one): Should prevent quantity from going BELOW 0
        if quantity > item.quantity:
            raise ValueError(f"Cannot remove {quantity} units; only {item.quantity} available")
        item.quantity -= quantity
        return item.quantity

    def get_total_value(self) -> float:
        # BUG 3 (Null safety): items could have None price from external data
        return sum(item.price * item.quantity for item in self.items.values())

    def get_low_stock_items(self, threshold: int = 5) -> list[InventoryItem]:
        return [item for item in self.items.values() if item.quantity < threshold]

    def apply_discount(self, name: str, discount_percent: Optional[float]) -> float:
        item = self.items.get(name)
        if item is None:
            raise KeyError(f"Item '{name}' not found")
        # BUG 3 companion: discount_percent could be None — no null check
        discounted_price = item.price * (1 - discount_percent / 100)
        return discounted_price
```

---

## Part 1: Orient Claude (5 minutes)

Start Claude Code:
```bash
claude
```

Ask Claude to read and understand the file before doing anything:
```
Read inventory.py and describe what this class does. Don't suggest any
changes yet — just orient me.
```

---

## Part 2: Find the Bugs (15 minutes)

Ask Claude to identify bugs without fixing them:
```
Without making any changes, analyze inventory.py and identify all bugs.
For each bug:
1. Name the type of bug (logic error, null safety, off-by-one, etc.)
2. Describe exactly what will happen when the buggy code runs
3. Give an example input that would trigger it
```

**Expected:** Claude should find all three bugs. If it finds only two, give it this hint:
```
There's a third bug. Hint: it involves None values. Look at get_total_value()
and apply_discount() together.
```

---

## Part 3: Fix the Bugs (15 minutes)

Now ask Claude to fix each bug with the minimal change:

**Fix Bug 1:**
```
Fix Bug 1 (the quantity logic in add_item). Minimal change only —
don't refactor, don't rename, don't add features.
```

**Fix Bug 2:**
```
Fix Bug 2 (the remove_item logic). The fix should prevent quantity from
going negative under any circumstances. Minimal change only.
```

**Fix Bug 3:**
```
Fix Bug 3 (the None safety issues). Both get_total_value() and apply_discount()
need to handle None prices gracefully:
- get_total_value() should skip items with None price
- apply_discount() should raise ValueError if discount_percent is None
Make only these two changes.
```

Verify each fix makes sense before approving it.

---

## Part 4: Write Tests (15 minutes)

Now generate the test suite:
```
Write a pytest test file called test_inventory.py that covers:

1. add_item: adding a new item (should create it)
2. add_item: adding to an existing item (should ACCUMULATE, not replace — this is Bug 1)
3. remove_item: removing less than available (should succeed, return remaining)
4. remove_item: removing exactly the available quantity (should succeed, return 0)
5. remove_item: removing more than available (should raise ValueError)
6. remove_item: removing from nonexistent item (should raise KeyError)
7. get_total_value: normal case with multiple items
8. get_total_value: with one item having None price (should skip it)
9. apply_discount: valid discount (should return discounted price)
10. apply_discount: None discount_percent (should raise ValueError)
11. get_low_stock_items: mix of low and normal stock, correct items returned

Each test name should clearly describe the scenario being tested.
```

Run the tests:
```bash
pytest test_inventory.py -v
```

---

## Part 5: Commit (5 minutes)

```
Stage inventory.py and test_inventory.py and create a git commit.
The commit message should reference that this fixes three bugs and adds
test coverage for the fixed code paths.
```

---

## Success Criteria

- [ ] All three bugs identified correctly before fixing
- [ ] Each fix is minimal — no unnecessary changes
- [ ] All 11 tests pass
- [ ] At least one test directly covers each bug scenario (regression tests)
- [ ] Code committed with a descriptive commit message
- [ ] You can explain why Bug 1 was subtle (the original code looked correct at a glance)
