# Trabalho-2-PM
Novo 2


import random

def encontrar_menor(lista):
    menor = lista[0]
    menor_indice = 0
    for i in range(1, len(lista)):
        if lista[i] < menor:
            menor = lista[i]
            menor_indice = i
    return menor_indice

def ordenacao_por_selecao(lista):
    nova_lista = []
    for i in range(len(lista)):
        menor = encontrar_menor(lista)
        nova_lista.append(lista.pop(menor))
    return nova_lista

tamanho = int(input("Digite o tamanho da lista: "))
lista = random.sample(range(0, tamanho * 5), tamanho)

print("Lista original:")
print(lista)

ordenada = ordenacao_por_selecao(lista)

print("\nLista ordenada:")
print(ordenada)
