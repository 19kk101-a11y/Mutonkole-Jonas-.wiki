
# print("Bienvenue dans le jeu : Devine le nombre !")
print("J'ai choisi un nombre entre 1 et 100. Essaie de le deviner !")

`nombre_secret = random.randint(1, 100)`


essais = 0
trouve = False

while not trouve:
    # L'utilisateur propose un nombre
    proposition = int(input("Entre ton nombre : "))
    essais += 1

    if proposition < nombre_secret:
        print("Trop petit ! Essaie encore.")
    elif proposition > nombre_secret:
        print("Trop grand ! Essaie encore.")
    else:
        print(f"Bravo 🎉 ! Tu as trouvé le nombre {nombre_secret} en {essais} essais.")
        trouve = True
