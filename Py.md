# Général
```py
def somme(n):
    if n==0:
        return 0
    else :
        return n+somme(n-1)
n = int(input("Donnez un entier non nul"))
print(n)


#EX 2 Calcul d'une puissance
def puissance(x,n):
    if n>0:
        return x*puissance(x,n-1)
    else: return 1

print(puissance(2,8))
                           
#EX 3 Factorielle

def factorielle(n):
    if n<2:u=1
    else:
```
# Nombre premier
```py
from math import *
def estpremier(n):
    #true : est premier
    #false: non premier donc composé
    if n<7:
        if n in (2,3,5):
            return True
        else:
            return False
        if n%2==0:
            return False
    k=3
    r=int(sqrt(n))
    while k<=r:
        if n%k==0:
            return False
        k=k+2
    return True
p=int(input("Entrer un entier naturel >=2   "))
print(estpremier(p))
```
```py
"""Calculer la somme des n premiers entiers sans utiliser la formule: (n(n+1))/2"""
#avec FOR
n= int(input("saisir n "))
s = 0
for i in range(1,n+1):
    s=s+i
print(s)
```
```py
#faire la liste des diviseurs
def liste_diviseurs(nombre) :
    res = []
    for i in range (1, nombre+1) :
        if (nombre%i == 0):
            res.append(i)
    return res


#verifier si deux nombres sont premiers entre eux
def premiers(resa, resb) :
    for i in range (0, len(resa)):
        if(resa[i] in resb) and (resa[i]!=1):
            return False
    return True
    
usia = int(input("Donnez un nombre : "))
resa = liste_diviseurs(usia)
print(resa)
usib = int(input("Donnez un nombre : "))    
resb = liste_diviseurs(usib)
print(resb)
print (premiers(resa,resb))
```
# Carré
```py
n = int(input("de quel entier voulez-vous connaitre les premiers carrés?"))
p = int(input("combien de carrés voulez-vous calculer?"))

for i in range(1,p+1):
    r=n**(2**i)
    print("r=",r)
    print (n,"puissance",2**i,"=", n**(2**1))

```
# Palindrome
```py
def palindrome(a):
    if (a[::-1]) ==(a[::1]):
        return True
    else:
        return False
```
```py
def palindromeprof(a):
    b=len(a)-1
    for i in range(0,len(a)):
        if a[i]!=a[b]:
            return False
        b= b-1
mot = input ("Saisissez votre mot")
reponse = panlindromeprof(mot)
    if reponse == False:
        print(mot," n est pas palindrome")
    else:
        print(mot, "est palindrome")
```
# Création paquet carte
```py

from random import *

#fonctions
def creation_paquet_de_cartes(n):
    paquet=[]
    for i in range(1,n+1):
        paquet.append(i)
    return(paquet)

def distribution(paquet):
    paquetA=[]
    paquetB=[]
    n=len(paquet)
    p=int(n/2)

    for i in range(p):
        indice=randint(0,n-1)
        carte=paquet[indice]
        paquetA.append(carte)
        paquet.pop(indice)
        n=n-1
    paquetB=paquet
    return(paquetA, paquetB)

def somme(paquet):
    p=int(len(paquet))
    s=0
    for i in range(p):
        s=s+paquet[i]
    return s

#programme creation du paquet de cartes
n=int(input("Entrer le nombre de cartes"))
paquet= creation_paquet_de_cartes(n)
print(paquet)
#distribution
paquetA, paquetB = distribution(paquet)
```
# Création matrice
```py
def creationMatrice():
    l = int(input("nb de ligne ? "))
    c = int(input("nb de colonne ? "))
    m=[0]*l
    print(m)
    for i in range (l):
        print ("Saisissez la ligne ", i+1)
        m[i]=[0]*c
        for j in range (c):
            m[i][j] = int(input()) 
    return (m)

def sommeMatrices(A,B):
    l=len(A)
    c=len(A[0])
    for i in range(l):
        for j in range(c):
            A[i][j] = A[i][j] + B[i][j]
    return A

A = creationMatrice();
B = creationMatrice();
if len(A) == len(B) and len(A[0]) == len(B[0]):
    s = sommeMatrices(A,B)
    print("La somme est :", s)
else :
    print("La somme ne peut pas etre effectuee")
```
# Max/Min List
```py
def maxi():
    liste=[1,32,2,8,12,3,19,4,11]
    i=0
    maxi=liste[0]
    for i in range(len(liste)-1):
        if(liste[i]>maxi):
            maxi=liste[i]
    return maxi
            
                   
def mini():
    liste=[1,2,8,12,3,19,4,11]
    i=0
    mini=liste[0]
    for i in range(len(liste)-1):
        if(liste[i]<mini):
            mini=liste[i]
    return mini

def mini_negatif():
    liste=[-2,1,32,2,8,12,3,19,-4,4,11]
    i=0
    mini=liste[0]
    for i in range(len(liste)-1):
        if(liste[i]<mini):
            mini=liste[i]
    return mini

from random import*
def creation_liste():
    list = []*10
    while(len(list)!=10):
        n = randint(1,20)
        if n not in list:
            list.append(n)
    return list
    
def max_et_min(list):  #appeler l'argument
    #list = [2,4,1,8,7,10,9,5,6,3]
    mini=list[0];
    maxi=list[0];
    for i in range(len(list)-1):
        if(list[i]>maxi):
            maxi=list[i]
        elif(list[i]<mini):
            mini=list[i]
    #print ("le max et le min de la liste",list, "sont",maxi, mini)
    return maxi,mini

listE = creation_liste()
print(listE)
maxi,mini= max_et_min(listE)#argument principal de la fonction
print ("le max et le min de la liste",list, "sont",maxi, mini)  

```

# Tri
```py
def tri_bulle():
    liste=[20,1,5,3,80,7,40,16,26]
    n=0
    while (n<=len(liste)-1):
        for i in range(len(liste)-1):
            if(liste[i]>liste[i+1]):
                temp=liste[i]
                liste[i]=liste[i+1]
                liste[i+1]=temp
        n+=1
    return liste

def maxi(liste):
    i=0
    maxi=liste[0]
    for i in range(len(liste)-1):
        if(liste[i]>maxi):
            maxi=liste[i]
    return maxi

def tri_selection():
    liste=[20,1,5,3,80,18,7,40,16,26]
    liste1=[]
    i=0
    for i in range(len(liste)-1):
        max=maxi(liste)
        liste.remove(max)
        liste1.append(max)
    liste1.reverse()
    return liste1
```
