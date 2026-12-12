# Night Watch - Person 4 (Banking Ledger)

Ei repo ta **ROOTx Night Watch** team project er amar part (Person 4: Banking ledger).
Full team repo: https://github.com/topu-10j/ROOTx-NightWatch

## File gulo ki kore

- `app/ledger.py` - balance, credit, debit
- `app/holds.py` - hold reserve, release, verdict
- `app/pipeline.py` - decision order (credit, frozen, funds, rules, capacity, freeze, apply)
- `app/contracts.py` - shared types (Topu er likha, team er shared file)
- `tests/` - ledger er test

## Test chalano

```
pip install -r requirements.txt
python -m pytest -q
```
