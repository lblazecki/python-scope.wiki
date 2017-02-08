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
  opseg = 20
  print(opseg)
  return

ispisi()
```

Ispisuje `20`.  
Definiriali smo variajblu `noviOpseg` u funkciji `ispisi` te ispisali vrijednost.  
Sada nesto malo teze!

 3. zad
```python
def ispisi():
  opseg = 20
  print(opseg)
  return

ispisi()
print(opseg)
```

Ispisuje 
`20` 
`NameError: name 'opseg' is not defined`
Ocekivali smo da ce se ispisati `20` dva puta. Sto se dogodilo?
`print(opseg)` unutar funkcije `ispisi` ispise varijablu `opseg`, ali  
`print(opseg)` izvan funkcije `ispisi` "ne vidi" varijablu `noviOpseg` i baci error. Zasto?

Zato sto varijabla unutar funckije nije vidljiva izvan funkcije.  
Scope je doseg vidljivost varijable. U nasem slucaju doseg(scope) varijable `opseg` je unutar funkcije `ispisi`.

Kako rijesiti sljedeci problem. Tako da funkcija vrati vrijednost.

```python
def ispisi():
  noviOpseg = 20
  print(noviOpseg)
  return noviOpseg

vraceniOpseg = ispisi()
print(vraceniOpseg)
```

Sada se ispisuje  
`20`  
`20`  
kako smo i ocekivali.

Sto kada iz funkcije pristupamo varijablama izvan funkcije. Hajdmo vidjeti :)






Ovo radi, zasto?
 2. zad
```python
noviOpseg = 20

def ispisi():
  print(noviOpseg)
  return

ispisi()
```

Ispisuje `20`. Opet ocekivano.