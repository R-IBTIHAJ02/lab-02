# Blockchain Lab 02: Transactions, Blocks, and Integrity Validation

| | |
|---|---|
| **Name** | Rana Ibtihaj |
| **Roll No** | 132251215 |
| **Semester** | 8 |
| **Course** | Introduction to Blockchain |
| **Lab** | Practical Lab 02 |
| **Environment** | Kali Linux (Python 3) |

---

## 1. Objective

This lab shows how a simple blockchain works. It has three main ideas:

1. A transaction is checked before it is accepted (insufficient funds check).
2. Accepted transactions are grouped into a block. Each block stores the hash of the previous block.
3. If someone changes old data, the hash no longer matches and the change is detected.

> **Note:** This is a simplified toy model. It does not have digital signatures, nonce checking, or consensus like a real blockchain.

---

## 2. Files in this Repository

| File | Description |
|------|-------------|
| `solution.py` | Main Python program (toy blockchain with tamper check) |
| `Lab_02_Complete_Step_by_Step_Solution.pdf` | Step-by-step solution of the lab |
| `Lab_02_Solved_Python_Code.pdf` | Solved Python source code |
| `README.md` | This file |
| `Screenshot_*.png` | Terminal screenshot of the program running |

---

## 3. Requirements

- Linux (Kali / Ubuntu / Debian)
- Python 3
- No external libraries needed (only `argparse`, `hashlib`, `json` from the standard library)

---

## 4. Commands Used

Create the lab folder and the file:

```bash
sudo su
mkdir lab2ibtihaj
cd lab2ibtihaj
nano solution.py
ls
```

Run the lab:

```bash
python3 solution.py
python3 solution.py --tamper
python3 -m py_compile solution.py
```

| Command | Purpose |
|---------|---------|
| `python3 solution.py` | Runs the normal demo: admits transactions, builds the chain, validates it |
| `python3 solution.py --tamper` | Same as above, then edits a transaction amount and validates again |
| `python3 -m py_compile solution.py` | Checks Python syntax (no output means no syntax errors) |

---

## 5. How the Program Works

### 5.1 Starting balances and transactions

```
Alice = 100
Bob   = 10
```

| # | From | To | Amount | Result |
|---|------|----|--------|--------|
| 1 | Alice | Bob | 60 | Accepted. Alice = 40, Bob = 70 |
| 2 | Bob | Alice | 50 | Accepted. Alice = 90, Bob = 20 |

Final balances: **Alice = 90, Bob = 20**.

### 5.2 Transaction admission

For every transaction the program checks whether the sender has enough balance. If `balance < amount`, the transaction is rejected with `REJECT insufficient funds`. Otherwise the balances are updated and the transaction is added to the accepted list.

### 5.3 Block layout

Each block is a dictionary with these fields:

```python
{
  'height': 1,
  'previous_hash': '<hash of the previous block>',
  'transactions': [ ... ],
  'hash': '<SHA-256 of the block body>'
}
```

- **Genesis block (height 0):** `previous_hash` is sixty-four zeros (`'0' * 64`) and it contains `[{'genesis': True}]`.
- **Block 1:** contains the accepted transactions and stores the genesis block hash in `previous_hash`.

### 5.4 Chain diagram

```
GENESIS [hash0]  ──►  BLOCK 1 [previous_hash = hash0 ; hash1]
```

`hash1` depends on the whole block body, so changing a transaction (or reordering transactions) changes the hash.

### 5.5 Hashing

The `digest()` function converts the block to JSON (sorted keys, compact separators) and calculates a **SHA-256** hash. The same data always gives the same hash, and any small change gives a completely different hash.

### 5.6 Validation

The `validate()` function goes through every block and checks:

1. The stored `hash` matches the recalculated hash of the block body. Otherwise it returns `block N content changed`.
2. The `previous_hash` matches the hash of the previous block. Otherwise it returns `block N points to wrong previous block`.

If both checks pass it returns `(True, 'hash links correct')`.

### 5.7 Tamper test

With `--tamper`, the program changes the amount of the first transaction in block 1 to `999` **after** the hash was recorded. Validation then recalculates the hash, finds a mismatch and returns:

```
(False, 'block 1 content changed')
```

This proves that the chain is **tamper-evident**.

---

## 6. Required Extension

The original scenario used a transfer of **25** from Alice to Bob. In that case Bob had only 35, so his transfer of 50 failed.

In the extension, Alice transfers **60** instead of 25. Bob now has 70, so the second transaction is also accepted. The program asserts:

- 2 accepted transactions
- Final balances `Alice = 90`, `Bob = 20`

---

## 7. Output

### Normal run: `python3 solution.py`

```
ACCEPTED: [{'from': 'Alice', 'to': 'Bob', 'amount': 60, 'nonce': 1}, {'from': 'Bob', 'to': 'Alice', 'amount': 50, 'nonce': 1}] BALANCES: {'Alice': 90, 'Bob': 20}
CHAIN: [(0, 'a6f9467941b1'), (1, 'd6a1a4a2a158')]
VALID BEFORE TAMPER: (True, 'hash links correct')
PASS: transaction admission and tamper evidence demonstrated.
```

### Tamper run: `python3 solution.py --tamper`

```
ACCEPTED: [{'from': 'Alice', 'to': 'Bob', 'amount': 60, 'nonce': 1}, {'from': 'Bob', 'to': 'Alice', 'amount': 50, 'nonce': 1}] BALANCES: {'Alice': 90, 'Bob': 20}
CHAIN: [(0, 'a6f9467941b1'), (1, 'd6a1a4a2a158')]
VALID BEFORE TAMPER: (True, 'hash links correct')
VALID AFTER TAMPER: (False, 'block 1 content changed')
PASS: transaction admission and tamper evidence demonstrated.
```

### Output explained

| Line | Meaning |
|------|---------|
| `ACCEPTED` | Transactions that passed the funds check |
| `BALANCES` | Final account balances |
| `CHAIN` | `(block height, first 12 characters of the block hash)` |
| `VALID BEFORE TAMPER` | Validation result on the untouched chain |
| `VALID AFTER TAMPER` | Validation result after the data was changed |
| `PASS` | Both transaction admission and tamper evidence were demonstrated |

---

## 8. Source Code

```python
#!/usr/bin/env python3
"""Week 02: create a toy block chain with account balances and tamper check."""
import argparse, hashlib, json

def digest(obj):
    return hashlib.sha256(json.dumps(obj, sort_keys=True, separators=(',', ':')).encode()).hexdigest()

def make_block(index, previous, transactions):
    block = {'height': index, 'previous_hash': previous, 'transactions': transactions}
    block['hash'] = digest(block)
    return block

def validate(chain):
    for i, block in enumerate(chain):
        body = {k: v for k, v in block.items() if k != 'hash'}
        if block['hash'] != digest(body):
            return False, f'block {i} content changed'
        if i and block['previous_hash'] != chain[i-1]['hash']:
            return False, f'block {i} points to wrong previous block'
    return True, 'hash links correct'

p = argparse.ArgumentParser()
p.add_argument('--tamper', action='store_true')
args = p.parse_args()

balances = {'Alice': 100, 'Bob': 10}
txs = [{'from': 'Alice', 'to': 'Bob', 'amount': 60, 'nonce': 1},
       {'from': 'Bob', 'to': 'Alice', 'amount': 50, 'nonce': 1}]
accepted = []
for t in txs:
    if balances[t['from']] < t['amount']:
        print('REJECT insufficient funds:', t)
    else:
        balances[t['from']] -= t['amount']
        balances[t['to']] += t['amount']
        accepted.append(t)

chain = [make_block(0, '0'*64, [{'genesis': True}])]
chain.append(make_block(1, chain[0]['hash'], accepted))
print('ACCEPTED:', accepted, 'BALANCES:', balances)
assert len(accepted) == 2 and balances == {'Alice': 90, 'Bob': 20}
print('CHAIN:', [(b['height'], b['hash'][:12]) for b in chain])
print('VALID BEFORE TAMPER:', validate(chain))
if args.tamper:
    chain[1]['transactions'][0]['amount'] = 999
    print('VALID AFTER TAMPER:', validate(chain))
    assert not validate(chain)[0]
else:
    assert validate(chain)[0]
print('PASS: transaction admission and tamper evidence demonstrated.')
```

---

## 9. Viva Questions and Answers

**Q1. What is the difference between submitted and confirmed?**
A submitted transaction is only a candidate. A confirmed transaction has been admitted into an accepted block under the system rules.

**Q2. Why do we keep `previous_hash`?**
It links the blocks in order. Without it, the validator cannot detect a broken relationship between blocks.

**Q3. Does hashing prove that the sender approved a transfer?**
No. Hashing only gives integrity. Digital signatures and authorization checks are separate requirements.

---

## 10. Limitations and Safety Notes

- The `nonce` in the sample transactions is **data only**. This program does not enforce nonce sequencing.
- A recalculated hash can show that data was changed, but it cannot verify who sent a transaction. **Integrity is not authorization.**
- There are no digital signatures, no consensus, no fees and no finality in this toy model.
- `python3 -m py_compile` only checks syntax. It does not prove that the program is secure.
- This project is for **educational / simulation** purposes only.

---

## 11. Learning Outcomes

- Understand how a transaction is validated before it enters a ledger
- Understand how blocks are linked using hashes
- See how tampering with old data is detected
- Practice running and testing Python programs from the Linux terminal
