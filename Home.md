# python-scope
Objasniti sto je scope u programiranju i kako funkcionira u Pythonu te cemu sluzi global keyword


Scope je najjednostavnije objasniti pomocu primjera, pa krenimo.

1. zad  
```python
opseg = 12
print(opseg)
```

Ispisuje `12`. To smo i ocekivali, ajmo dalje.

2. zad
```python
def ispisi():
  noviOpseg = 20
  print(noviOpseg)
  return

ispisi()
```

Ispisuje `20`. Opet ocekivano.

3. zad
```python
noviOpseg = 20

def ispisi():
  print(noviOpseg)
  return

ispisi()
```

Ispisuje `20`. Opet ocekivano.